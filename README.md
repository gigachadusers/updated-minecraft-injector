<div align="center">

# minecraft java 1.21.11 dll injector by t.me/wizz3ard

![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Language](https://img.shields.io/badge/Language-C++-00599C)
![Status](https://img.shields.io/badge/Status-Security%20Research-success)
![License](https://img.shields.io/badge/Purpose-Responsible%20Disclosure-orange)

---

</div>

---

#  Overview

- Process enumeration using ToolHelp32 APIs
- Detection of target processes
- Reading binary data into memory
- Simple in-memory byte transformation
- Remote memory allocation
- Remote memory writing
- Remote thread creation using Windows APIs
- Cleanup of allocated resources and handles

---

# Technical Components

## Process Discovery

The application continuously monitors running processes until a target executable is detected.

Windows APIs used:

- `CreateToolhelp32Snapshot`
- `Process32First`
- `Process32Next`

---

## Binary Loading

loads a DLL from disk into memory using standard C++ file streams before further processing.

Features:

- Binary file loading
- Memory buffering

---

## Memory Transformation

The binary buffer undergoes a reversible XOR transformation before later restoration.

Current implementation:

```
byte ^= 0xAA
```

This transformation is a simple byte obfuscation mechanism.

---

## Remote Process Interaction

The project used Windows APIs including:

- `OpenProcess`
- `VirtualAllocEx`
- `WriteProcessMemory`
- `CreateRemoteThread`
- `LoadLibraryA`

---

## Resource Management

The proof of concept includes cleanup routines for:

- Process handles
- Thread handles
- Remote memory
- Snapshot handles

---

# 🛠 APIs Used

| API | Purpose |
|------|----------|
| OpenProcess | Opens target process |
| CreateToolhelp32Snapshot | Enumerates running processes |
| Process32First / Process32Next | Process iteration |
| VirtualAllocEx | Allocates memory remotely |
| WriteProcessMemory | Writes remote memory |
| CreateRemoteThread | Starts remote execution |
| LoadLibraryA | Loads DLL into target process |
| WaitForSingleObject | Synchronization |
| CloseHandle | Resource cleanup |

---

# How It Works

Enumerates running processes until the target process is detected.
Loads the specified DLL into memory.
Applies a simple XOR byte transformation to the DLL buffer.
Opens the target process with the required access rights.
Resolves the required Windows API functions dynamically.
Allocates memory inside the target process.
Writes data into the allocated remote memory.
Creates a remote thread that invokes LoadLibraryA.
Waits for execution to complete.
Frees allocated memory and closes all handles.

---

# Disclaimer

im not responsible for bans

---

<div align="center">

 coded by t.me/wizz3ard

</div>
