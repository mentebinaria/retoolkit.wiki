## [HyperDbg](https://github.com/HyperDbg/HyperDbg)

HyperDbg is great open-source, hypervisor-assisted, user-mode, and kernel-mode Windows debugger with a focus on using modern hardware technologies. Its use involves some [initial setup](https://docs.hyperdbg.org/getting-started/build-and-install#running-hyperdbg). After you're done with it, open a Command Prompt and type `hyperdbg-cli` to start. Read the documentation to learn its commands. :)

## [x64dbg](https://x64dbg.com)

Both 32 and 64-bit versions. It also includes plugins and scripts.

### Plugins

| Plugin name                                                                           | Description                                                  |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| [checksec](https://github.com/klks/checksec)                                          | Checks for security features in the target                   |
| [MapoAnalyzer](http://maposafe.net/index/news/show/id/14.html)                        | Pseudo-C decompiler                                          |
| [Multiline Ultimate Assembler](https://github.com/m417z/Multiline-Ultimate-Assembler) | Assembler that makes the reverse engineer's like much easier |
| [OllyDumpEx](http://low-priority.appspot.com/ollydumpex/)                             | Process dumper                                               |
| [ScyllaHide](https://github.com/x64dbg/ScyllaHide)                                    | Must have plugin to deal with anti-debug routines            |
| [SlothBP](https://github.com/x64dbg/SlothBP)                                          | Put breakpoints at known API functions                       |
| [SwissArmyKnife](https://github.com/Nukem9/SwissArmyKnife)                            | I mainly use it to import .MAP files generated from IDA      |
| [xAnalyzer](https://github.com/ThunderCls/xAnalyzer)                                  | Analyse API function calls to show you the parameters        |
| [xSelectBlock](https://github.com/morsisko/xSelectBlock)                              | Adds a widget and a command to easier selecting a block      |
| [YaraGen](https://github.com/mrexodia/YaraGen)                                        | Generate Yara rules based on code from targets               |

### Scripts

In `%AppFolder%\debuggers\x64dbg\scripts` folder, you will also find [scripts](https://github.com/x64dbg/Scripts) to help with unpacking.
