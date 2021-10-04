## [7-Zip](https://www.7-zip.org)
You know it. It's a great archiver, but it also opens and is able to parse and extract things from PE files, OLE files and others. Really a must.

## [CyberChef](https://gchq.github.io/CyberChef/)
A web app that runs locally and provides a set of useful tools like converters (base64, ROT13, etc).

## [Error Lookup](https://github.com/zodiacon/AllTools)
Nice simple tool to show description from error codes used by Windows API. It supports input both in decimal or hexadecimal prefixed a `0x` prefix.

## [Java Runtime Environment (JRE)](https://www.java.com/en/download/manual.jsp)
Needed by the Java analysis tools.

## [manw](https://github.com/leandrofroes/manw)
Have you ever needed manpages-like documentation for Windows API functions? Now you have it. Let's say you want to see how `LoadLibrary` function works, just open a Command Prompt and use `manw` like this:

```
c:\>manw loadlibrary
LoadLibraryA function (libloaderapi.h) - Win32 apps

Exported by: Kernel32.dll

Loads the specified module into the address space of the calling process.

HMODULE LoadLibraryA(
  LPCSTR lpLibFileName
);

Return value: If the function succeeds, the return value is a handle to the module.If the function fails, the return value is NULL.

Source: https://docs.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibrarya
```
Or maybe you want to remember how Process Environment Block (PEB) structure looks like:

```
c:\Users\User\Desktop>manw PEB
PEB (winternl.h) - Win32 apps

Contains process information.

typedef struct _PEB {
  BYTE                          Reserved1[2];
  BYTE                          BeingDebugged;
  BYTE                          Reserved2[1];
  PVOID                         Reserved3[2];
  PPEB_LDR_DATA                 Ldr;
  PRTL_USER_PROCESS_PARAMETERS  ProcessParameters;
  PVOID                         Reserved4[3];
  PVOID                         AtlThunkSListPtr;
  PVOID                         Reserved5;
  ULONG                         Reserved6;
  PVOID                         Reserved7;
  ULONG                         Reserved8;
  ULONG                         AtlThunkSListPtr32;
  PVOID                         Reserved9[45];
  BYTE                          Reserved10[96];
  PPS_POST_PROCESS_INIT_ROUTINE PostProcessInitRoutine;
  BYTE                          Reserved11[128];
  PVOID                         Reserved12[1];
  ULONG                         SessionId;
} PEB, *PPEB;

Source: https://docs.microsoft.com/en-us/windows/win32/api/winternl/ns-winternl-peb
```
Another good thing of `manw` is that it creates a local cache for the things you queried to preventing it from going to the internet all the time. Neat stuff.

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




