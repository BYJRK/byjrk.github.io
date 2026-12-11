---
title: "C# 中如何更省心地运行外部命令并处理输入输出？（二）：CliWrap"
slug: "run-external-commands-and-handle-input-output-2"
description: "承接上一篇对 SimpleExec 的介绍，本文带来功能更全面的 CliWrap，通过不可变命令配置、实时事件流、输入输出重定向与优雅取消，应对更复杂的外部进程交互场景。"
date: 2026-12-11
categories:
  - dotnet
  - nuget
tags:
  - dotnet
  - csharp
  - nuget
  - cli
  - io
---

[上一篇文章](/posts/run-external-commands-and-handle-input-output/)介绍了轻量级的 SimpleExec。在只需要启动外部程序，或者一次性拿到简短文本输出的场景下，SimpleExec 非常顺手；但遇到实时读取流式输出、向标准输入传递数据或灵活重定向输出等需求时，它的能力便不够用了。

这篇文章接着介绍功能更为全面的 [CliWrap](https://github.com/Tyrrrz/CliWrap)。它在 `System.Diagnostics.Process` 之上构建了一套严谨的抽象，采用链式 API 组织命令配置，原生支持异步执行、灵活的输入输出重定向、实时事件流以及优雅取消。

## 基本用法

在 CliWrap 中，核心概念是代表一条待执行命令的 `Command` 对象。使用时以 `Cli.Wrap` 作为入口指定目标程序，接着通过一系列 `With...` 扩展方法完成配置，最后调用执行方法启动进程。

### 执行命令与传递参数

我们仍以调用 FFmpeg 转换视频为例，使用 CliWrap 的基础写法如下：

```csharp
using CliWrap;

CommandResult result = await Cli.Wrap("ffmpeg")
    .WithArguments(["-i", "input.webm", "output.mp4"])
    .ExecuteAsync();
```

CliWrap 采用纯异步设计，没有提供同步的 `Execute` 方法。默认情况下，标准输入、标准输出和标准错误都会被导向 NULL。进程运行结束后，返回的 `CommandResult` 中包含了退出码以及运行时间相关的元数据：

- `ExitCode`：进程退出码
- `IsSuccess`：退出码是否为 `0`
- `StartTime` / `ExitTime`：进程的启动时间与退出时间（`DateTimeOffset`）
- `RunTime`：执行总耗时（`TimeSpan`）

在构造命令行参数时，除了像上面那样直接向 `WithArguments` 传入字符串集合（当然还可以传入纯字符串，但是并不推荐，除非指令过于简单），还可以使用基于构造器（`ArgumentsBuilder`）的重载。当参数中包含数值类型，或者需要根据条件动态拼接选项时，这种写法会清晰许多：

```csharp
bool overwrite = true;

await Cli.Wrap("ffmpeg")
    .WithArguments(args =>
    {
        if (overwrite)
        {
            args.Add("-y");
        }

        args.Add("-i").Add("my input.webm")
            .Add("-crf").Add(23)
            .Add("my output.mp4");
    })
    .ExecuteAsync();
```

因为本质上传递的是回调函数，所以我们还可以将复杂的命令行参数构造逻辑封装到方法中，并挑选合适的进行传递。

每次调用 `Add` 填入的参数都会被自动转义，无需手动处理路径中的空格或引号。

### 不可变对象（Immutable）

实际开发中，我们经常需要围绕同一个工具或同一个工作目录，接连执行好几条不同的命令。得益于 `Command` **不可变（Immutable）**的设计，每次调用 `WithArguments`、`WithWorkingDirectory` 等配置方法都会返回一个全新的实例，原对象本身不会受影响。

利用这个特性，我们可以先定义好一个包含公共配置的基础命令，再按需派生出具体的执行指令：

```csharp
var git = Cli.Wrap("git").WithWorkingDirectory(@"C:\Projects\MyApp");

await git.WithArguments(["fetch", "--all"]).ExecuteAsync();
await git.WithArguments(["status", "-s"]).ExecuteAsync();
```

### 配置工作目录和环境变量

如果命令需要在指定目录下运行，或者需要临时调整环境变量，可以直接通过 `WithWorkingDirectory` 和 `WithEnvironmentVariables` 来配置：

```csharp
await Cli.Wrap("dotnet")
    .WithArguments(["build", "-c", "Release"])
    .WithWorkingDirectory(@"C:\Projects\MyApp")
    .WithEnvironmentVariables(env => env
        .Set("DOTNET_CLI_UI_LANGUAGE", "en-US")
        .Set("DOTNET_NOLOGO", "true"))
    .ExecuteAsync();
```

除了上面的链式构造器写法，`WithEnvironmentVariables` 也支持直接传入字典。这里配置的变量会叠加在当前进程的环境变量之上；如果想在子进程里屏蔽某个继承过来的环境变量，只需要把它的值设为 `null`。

### 处理退出码和异常

默认情况下，只要外部进程返回非零退出码，CliWrap 就会直接抛出异常。如果你调用的是后面提到的 `ExecuteBufferedAsync()`，异常信息里还会顺带附上标准错误的内容，方便我们排查失败原因。

不过有些命令行工具会把特定的非零退出码当作正常的业务状态（比如 `git diff --exit-code` 在存在文件改动时会返回 `1`）。遇到这种情况，可以通过 `WithValidation(CommandResultValidation.None)` 关闭自动校验，手动检查 `ExitCode`：

```csharp
var result = await Cli.Wrap("git")
    .WithArguments(["diff", "--exit-code"])
    .WithValidation(CommandResultValidation.None)
    .ExecuteAsync();

if (result.ExitCode == 0)
{
    Console.WriteLine("没有未暂存的差异");
}
else if (result.ExitCode == 1)
{
    Console.WriteLine("存在未暂存的差异");
}
else
{
    Console.Error.WriteLine($"命令执行异常，退出码：{result.ExitCode}");
}
```

### 获取缓冲输出

前面提到 `ExecuteAsync()` 默认会丢弃所有输出。如果我们希望等命令跑完后直接拿到完整的标准输出和标准错误文本，可以改用 `ExecuteBufferedAsync()`：

```csharp
using CliWrap;
using CliWrap.Buffered;

var result = await Cli.Wrap("ffprobe")
    .WithArguments([
        "-v", "error",
        "-show_format",
        "-show_streams",
        "-of", "json",
        "input.webm"
    ])
    .ExecuteBufferedAsync();

Console.WriteLine(result.StandardOutput);
Console.Error.WriteLine(result.StandardError);
```

返回的结果除了包含前面提到的退出码和耗时信息外，还多了 `StandardOutput` 和 `StandardError` 两个字符串属性，而且也支持直接做元组解构：

```csharp
var (exitCode, stdOut, stdErr) = await Cli.Wrap("ffprobe")
    .WithArguments(["-v", "error", "-show_format", "input.webm"])
    .ExecuteBufferedAsync();
```

默认情况下，`ExecuteBufferedAsync()` 使用 `Encoding.Default` 解码文本。如果外部程序输出中文遇到了乱码，可以在方法里传入指定编码，比如 `ExecuteBufferedAsync(Encoding.UTF8)`（也可以分别为标准输出和标准错误指定不同的编码）。

{{< notice note >}}
`ExecuteBufferedAsync()` 会把进程的所有输出都先缓存在内存里，等进程退出后再一次性解码成字符串。如果目标程序会持续输出大量日志、输出二进制数据，或者需要实时展示执行进度，就不太适合使用它，可以改用后面介绍的事件流或输入输出重定向（Pipe）。
{{< /notice >}}

## 事件流与实时输出

前面两个方法都得等外部进程完全退出后才能拿到结果。如果命令耗时比较长，我们需要在运行期间实时拿到输出（比如展示 FFmpeg 的转码进度，或者实时打印编译日志），就可以使用 CliWrap 的**事件流**模型。

它把进程从启动到结束的过程拆成了四类事件：

- `StartedCommandEvent`：进程启动时触发，能拿到进程 ID（`ProcessId`）
- `StandardOutputCommandEvent`：标准输出每产生新的一行时触发，内容在 `Text` 里
- `StandardErrorCommandEvent`：标准错误每产生新的一行时触发，内容同样在 `Text` 里
- `ExitedCommandEvent`：进程退出时触发，能拿到退出码（`ExitCode`）

CliWrap 支持用异步数据流（`await foreach`）和响应式数据流（`IObservable`）两种方式来消费这些事件。日常开发中最常用的是前者，直接调用 `ListenAsync()` 就能配合 `await foreach` 和 `switch` 逐条处理事件。如果在用 ReactiveUI、R3 这类响应式框架，大家可以自行了解它的 `Observe()` 方法。

```csharp
using CliWrap;
using CliWrap.EventStream;

var cmd = Cli.Wrap("dotnet").WithArguments(["build"]);

await foreach (var cmdEvent in cmd.ListenAsync())
{
    switch (cmdEvent)
    {
        case StartedCommandEvent started:
            Console.WriteLine($"进程已启动，PID：{started.ProcessId}");
            break;
        case StandardOutputCommandEvent stdOut:
            Console.WriteLine($"[OUT] {stdOut.Text}");
            break;
        case StandardErrorCommandEvent stdErr:
            Console.Error.WriteLine($"[ERR] {stdErr.Text}");
            break;
        case ExitedCommandEvent exited:
            Console.WriteLine($"进程已退出，退出码：{exited.ExitCode}");
            break;
    }
}
```

同样地，`ListenAsync()` 默认也使用 `Encoding.Default` 解码文本，遇到中文乱码时可以传入 `Encoding.UTF8` 等编码。

`ListenAsync()` 还有一个很实用的特性，就是自带**背压（Back pressure）**机制。当循环体还在处理当前这一行输出时，CliWrap 内部会暂停读取，直到进入下一次循环才继续拉取下一行。这样即使外部进程短时间内输出大量日志，数据也不会在内存中无限堆积。

{{< notice warning >}}
如果在 `await foreach` 循环里提前 `break`、`return` 或者抛出了未捕获的异常，CliWrap 会直接强行终止底层的外部进程。另外，只要没关闭退出码校验，当进程最终返回非零退出码时，遍历到最后依然会抛出异常。
{{< /notice >}}

## 输入输出重定向（Pipe）

默认情况下，CliWrap 会把子进程的标准输入、标准输出和标准错误全部导向空设备。如果我们需要主动向进程传入数据（例如一段 JSON 文本或文件流），或者希望把输出直接写入文件、同时转发给多个目标，就可以使用 CliWrap 的管道（Pipe）模型。

CliWrap 用两个概念来描述数据流向：`PipeSource` 负责为标准输入提供数据，`PipeTarget` 负责接收标准输出或标准错误的数据。配置时可以分别调用 `WithStandardInputPipe`、`WithStandardOutputPipe` 和 `WithStandardErrorPipe`：

```csharp
await using var input = File.OpenRead("data.csv");
await using var output = File.Create("sorted.csv");

await Cli.Wrap("sort")
    .WithStandardInputPipe(PipeSource.FromStream(input))
    .WithStandardOutputPipe(PipeTarget.ToStream(output))
    .ExecuteAsync();
```

针对日常开发中的常见场景，`PipeSource` 和 `PipeTarget` 都内置了开箱即用的工厂方法：

- **常用输入源（`PipeSource`）**：支持从字符串（`FromString`）、字节数组（`FromBytes`）、文件（`FromFile`）、流（`FromStream`）以及另一个命令的输出（`FromCommand`）读取数据。
- **常用输出目标（`PipeTarget`）**：支持写入文件（`ToFile`）、流（`ToStream`）、`StringBuilder`（`ToStringBuilder`），也可以通过 `ToDelegate` 传入同步或异步回调，按行处理输出文本。

如果希望同一份输出同时流向多个地方（例如一边实时打印日志，一边保存到文件），可以使用 `PipeTarget.Merge` 把多个目标合并起来：

```csharp
var cmd = Cli.Wrap("mysqldump")
    .WithArguments(["-u", "root", "mydb"])
    .WithStandardOutputPipe(PipeTarget.Merge(
        PipeTarget.ToDelegate(Console.WriteLine),
        PipeTarget.ToFile("backup.sql")
    ));

await cmd.ExecuteAsync();
```

{{< notice note >}}
默认配置下（`PipeTarget.Null`），CliWrap 根本不会为子进程打开对应的输出流，这样可以省去读取和丢弃无用数据的开销。不过极少数命令行程序会检查输出流是否可用，遇到这种情况时，可以显式传入 `PipeTarget.ToStream(Stream.Null)` 来替代默认行为。
{{< /notice >}}

顺带一提，CliWrap 其实还重载了类似 Shell 的 `|` 管道运算符，可以直接把多个命令或流串成一行。不过在实际的 C# 开发中，我个人并不太推荐这种写法。在命令行里用 `|` 串联工具是因为缺乏高级语言的控制能力，而既然已经在写 C# 了，把多个外部进程黑盒串在一起反而容易丧失中间环节的类型校验和错误处理能力。更稳妥的做法还是借助前面的异步数据流（`ListenAsync()`）或缓冲输出，用正常的 C# 代码对结果做完校验和转换后，再交给下一次命令调用。

## 取消与超时控制

运行耗时较长的外部命令时，我们通常需要加上超时限制，或者支持用户中途取消任务。CliWrap 的所有执行方法（包括 `ExecuteAsync()`、`ExecuteBufferedAsync()` 和 `ListenAsync()`）都原生支持传入 `CancellationToken`。

配合 `CancellationTokenSource` 设置超时的写法非常直接：

```csharp
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));

try
{
    await Cli.Wrap("ffmpeg")
        .WithArguments(["-i", "input.mp4", "output.webm"])
        .ExecuteAsync(cts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("命令已超时或被取消");
}
```

当 `CancellationToken` 被触发时，CliWrap 会直接终止底层进程并抛出 `OperationCanceledException`。需要注意的是，方法会等到操作系统真正结束该进程后才返回，不会留下悬而未决的残留进程。

### 优雅取消与超时兜底

直接杀掉进程有时会带来副作用。例如 FFmpeg 正在写入视频文件尾部的元数据，或者某些工具在退出前需要清理临时文件，如果直接强行终止，很容易导致输出文件损坏。

针对这种场景，CliWrap 的执行方法支持传入**第二个 `CancellationToken`** 来触发优雅取消（参数顺序为先强制、后优雅）。触发优雅取消时，CliWrap 会向子进程发送中断信号，效果相当于在控制台里按下了 `Ctrl+C`，让程序有机会自己完成收尾工作再退出。

不过优雅取消依赖于子进程自身的配合，如果进程卡死或者干脆忽略了中断信号，任务就会一直挂在那里。因此在实际开发中，更稳妥的做法是把两个 Token 搭配起来：先触发优雅取消，如果过了几秒进程还没退出，再由强制取消来兜底：

```csharp
using var forcefulCts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
using var gracefulCts = new CancellationTokenSource(TimeSpan.FromSeconds(7));

try
{
    await Cli.Wrap("ffmpeg")
        .WithArguments(["-i", "input.mp4", "output.webm"])
        .ExecuteAsync(forcefulCts.Token, gracefulCts.Token);
}
catch (OperationCanceledException)
{
    Console.WriteLine("命令已取消");
}
```

上面的代码会在第 7 秒发出优雅取消信号，给 `ffmpeg` 留出 3 秒的收尾时间；如果到第 10 秒它依然没有退出，强制取消就会生效并直接终止进程。

## 总结

相比直接手写 `System.Diagnostics.Process`，CliWrap 用一套清晰、异步优先的链式 API 屏蔽了跨平台差异和流死锁等常见坑。无论是基础的命令配置与缓冲输出，还是带背压的实时事件流、输入输出重定向以及双 Token 优雅取消，日常开发中的绝大多数外部进程交互需求都能覆盖到。

结合上一篇介绍的 SimpleExec，两者的选型其实很明确：

- **SimpleExec**：适合写入构建脚本、CLI 工具或简单的自动化任务，只关心把命令跑起来或拿到最终文本，追求零心智负担。
- **CliWrap**：适合需要精细控制进程生命周期的场景，例如任务耗时较长、需要实时读取输出日志、向标准输入写入数据，或者需要超时与优雅取消兜底。

根据实际场景按需选择即可，以后在 C# 中调用外部命令也就无需再重复造轮子了。

另外，本文对控制台文本编码（`Encoding`）的相关细节只是简单带过，实际上在跨平台或处理中文输出时，编码问题往往藏着不少容易踩的坑。关于这部分的深入排查与处理方式，我们会在后续的文章中单独展开介绍。
