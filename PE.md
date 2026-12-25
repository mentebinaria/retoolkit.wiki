## [4n4lDetector](https://github.com/4n0nym0us/4n4lDetector)

Graphical program to detect PE and ELF anomalies.

## [capa](https://github.com/mandiant/capa)

capa contains a set of rules to detect capabilities from PE files. To use it, open a Command Prompt and type:

    capa -h

## [Detect It Easy](https://github.com/horsicq/Detect-It-Easy)

Detect It Easy (DIE) is probably the best tool to identify protectors, packers, compilers and linkers used with PE files. It also has an integrated hexadecimal viewer, PE headers parsing/editing capabilities, hash tool, MIME tool and more.

## [dll_to_exe](https://github.com/hasherezade/dll_to_exe)

Command-line tool to convert a DLL to an EXE.

## [Exeinfo PE](http://www.exeinfo.xn.pl)

Old-school PE analyzer with very interesting features. To mention a few:

- Packer/Protector/Compiler detector.
- Find code caves (zero/NOP byte sequences).
- Overlay detection and extraction.
- Embedded files finder/extractor.
- Scripting (you can use it to patch files mainly).

## [FLOSS](https://github.com/mandiant/flare-floss)

FireEye (now Mandiant) Labs Obfuscated String Solver is a command-line program that to automatically deobfuscate strings from malware binaries. Open a Command Prompt see see its help:

    floss -H

## [PE-Bear](https://hshrzd.wordpress.com/pe-bear/)

Very complete graphical tool to analyze PE files. It parses and can edit all PE headers, add sections, show statistics, disassemble and more.

## [pe_unmapper](https://github.com/hasherezade/pe_unmapper)

Command-line tool to convert PE files between virtual (memory) and raw (disk) alignments. It's useful to recover executables dumped from memory. Open a Command Prompt and type:

    pe_unmapper /in dump.mem /base 02660000 /out payload.dll

The `/base` parameter is the address, in hexadecimal, where the image was loaded.

## [PEAnatomist](https://rammerlabs.alidml.ru/en/peanatomist.html)

Graphical viewer for PE files that shows almost all known structures and some undocumented ones. It also supports libraries (`.lib`), object files (`.obj`), and debug information files (DBG and PDB).

## [pestudio](https://www.winitor.com)

PE viewer with a strong focus on malware first assessment. Features include VirusTotal check, suspicious strings highlight and ATT@CK matrix mapping.

## [PPEE (puppy)](https://www.mzrst.com)

Full-featured PE analyzer graphical tool. It has support for .NET files, calculates checksum such as TLSH, Authentihash, and much more.

## [readpe](https://github.com/mentebinaria/readpe)

A set of command-line tools to work with PE files. Tools include:

- readpe - a PE parser
- pedis - a disassembler
- peres - a resource extractor
- pescan - a scanner
- pepack - a packer detector
- pesec - a security features detector and certificate extractor

readpe tools support different output formats including JSON, XML and HTML. It's nice for file processing at scale.

## [Resource Hacker](http://www.angusj.com/resourcehacker/)

ResHack is a must. It can do literally anything related to PE resources, including compiling and decompiling RC scripts and extracting resources. It also runs from the command-line. It can be useful particularly useful because some malware samples use resources to store configuration files or additional payloads in the .rsrc section. Normally you see calls to functions like `FindResource`, `LoadResource`, etc. A good example is [HDDCryptor/Mamba ransomware](https://blog.trendmicro.com/trendlabs-security-intelligence/hddcryptor-updates-still-credible-threat/).

## [Speakeasy](https://github.com/mandiant/speakeasy)

Powerful (and Python library) to emulate PE binaries and Windows API calls.

## [Stud_PE](https://www.cgsoftlabs.ro/studpe.html)

PE analyzer with interesting features, including a very useful PE header comparison.

## [UWPSpy](https://github.com/m417z/UWPSpy)

An inspection tool for UWP and WinUI 3 applications. Seamlessly view and manipulate UI elements and their properties in real time.

## [WinAPI Search](https://dennisbabkin.com/winapisearch/)

Let's say you want to find which DLL contain a certain function, what do you do? That's basically what WinAPI Search is for. But the author went further and added support to regex, error code search, and more.
