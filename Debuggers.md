## [Cutter](https://cutter.re)
RE Platform powered by Rizin framework (previously it was the GUI for radare2).

## [x64dbg](https://x64dbg.com)
Both 32 and 64-bit versions. It also includes plugins and scripts.

### Plugins

|Plugin name|Description|
|---|---|
|ASLR Removal|Creates a copy of the target executable without the ASLR bit set|
|checksec|Checks for security features in the target|
|MapoAnalyzer|Pseudo-C decompiler|
|[MiniDump](https://github.com/mrexodia/MiniDumpPlugin/)|Adds a `minidump` command to save the current state in a full minidump|
|Multiline Ultimate Assembler|Assembler that makes the reverse engineer's like much easier|
|OllyDumpEx|Process dumper|
|ScyllaHide|Must have plugin to deal with anti-debug routines|
|SwissArmyKnife|I mainly use it to import .MAP files generated from IDA|
|xAnalyzer|Analyse API function calls to show you the parameters|
|[xSelectBlock](https://github.com/morsisko/xSelectBlock)|Adds a widget and a command to easier selecting a block|
|YaraGen|Generate Yara rules based on code from targets|

### Scripts

In `%AppFolder%\x64dbg\scripts` folder you will also find [scripts](https://github.com/x64dbg/Scripts) to help with the unpacking of PECompact, UPX, FSG, MPRESS, and others.
