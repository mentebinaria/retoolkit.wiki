## [7-Zip](https://www.7-zip.org)
You know it. It's a great archiver, but it also opens and is able to parse and extract things from PE files, OLE files and others. Really a must.

## [CyberChef](https://gchq.github.io/CyberChef/)
A web app that runs locally and provides a set of useful tools like converters (base64, ROT13, etc).

## [Error Lookup](https://github.com/zodiacon/AllTools)
Nice simple tool to show description from error codes used by Windows API. It supports input both in decimal or hexadecimal prefixed a `0x` prefix.

## [Java Runtime Environment (JRE)](https://www.java.com/en/download/manual.jsp)
Needed by the Java analysis tools.

## [manw](https://github.com/leandrofroes/manw)
Have you ever needed manpages-like documentation for Windows API functions? Now you have it. You can also see the structures like _PEB and others.

## [SSView](https://www.mitec.cz/ssv.html)

Structured Storage Viewer is a program to open any structured storage files. From a malware analyst / reverser point of view, good examples include old Microsoft Office documents (.doc, .xls, etc) and MSI (Microsoft Installer Packages). These files use the [Compound Binary Format](https://en.wikipedia.org/wiki/Compound_File_Binary_Format) and are known by many names (CBF, CFBF, CDF, OLE, OLE2, etc). I know it's confusing. 😞 

If you are analyzing MSI files, be aware that they support [CustomAction](https://docs.microsoft.com/en-us/windows/win32/msi/summary-list-of-all-custom-action-types) tables. Both SSView and 7Zip are able to extract streams from a MSI package.

## [vt-cli](https://github.com/VirusTotal/vt-cli)

Everything you do in VirusTotal web UI from the command-line.

## [winapiexec](https://rammichael.com/winapiexec)

Call any Windows API function from the command-line. Examples:

    winapiexec user32.dll@MessageBox 0 "World!" "Hello" 0

Shorter way:

    winapiexec u@MessageBox 0 "World" "Hello" 0

`kernel32.dll` is the default if you don't specify a DLL:

    winapiexec @Sleep 0x3e8

It also supports nested functions. Check the author website.




