## [Embarcadero Dev-C++](https://github.com/Embarcadero/Dev-Cpp/)

Embarcadero Dev-C++ is a new and improved fork (sponsored by Embarcadero) of Bloodshed Dev-C++ and Orwell Dev-C++. It is a full-featured Integrated Development Environment (IDE) and code editor for the C/C++ programming language. It is useful to have in a malware analysis VM to quickly prototype C programs using the Windows API, writing loaders, patchers, etc.

It comes with TDM-GCC, whose command-line tools, such as `gcc`, `objdump`, and `strings`, are also available from the Command Prompt.

## [fasm](https://flatassembler.net)

The flat assembler (fasm) can be very useful while reversing stuff. For example, you may want to create an executable from a binary payload (some people would call it a "shellcode to executable conversion") this way:

![](assets/fasm.png)

Also, there are many interesting source code examples in the `%AppFolder%\programming\fasm\examples` directory.

## [Frida](https://frida.re)

Dynamic instrumentation toolkit. It lets you inject JavaScript code into running processes to hook functions, inspect memory, and more. Open a Command Prompt and type:

    frida -h

Other commands, such as `frida-ps` and `frida-trace`, are also available.

## [malduck](https://github.com/CERT-Polska/malduck)

Python library handy to malware analysts. Open a Command Prompt, type `python`, and import malduck to use it. For example:

    C:\>python
    >>> from malduck import aplib
    >>>
    >>> # Headerless compressed buffer
    >>> aplib(b'T\x00he quick\xecb\x0erown\xcef\xaex\x80jumps\xed\xe4veur`t?lazy\xead\xfeg\xc0\x00')
    b'The quick brown fox jumps over the lazy dog'

There is also a `malduck` command. Type `malduck --help` to see its options, and check malduck's GitHub page for more examples.

## [Python](https://www.python.org)

Python 3 interpreter (embeddable package). It is used in retoolkit mainly to execute the Python-based tools shipped with it, but you can also use it for doing whatever you want with Python. 🐍 Open a Command Prompt and type:

    python

> Since version 2026.12, it replaces WinPython. There is no longer a Python Command Prompt: `python`, `pip`, and the Python-based tools can be called from any Command Prompt or PowerShell. Graphical programs that depend on `tkinter`, such as IDLE, are not included.

The following modules are already installed via `pip`:

    autoit-ripper
    dumpulator
    frida-tools
    lief
    malduck
    oletools
    pefile
    pywin32
    requests
    XLMMacroDeobfuscator

To install others, use `pip install <module>`.
