## Rationale

When debugging remote Linux kernel targets, it will be useful to know several pieces of information:

1. The physical load address of the kernel, i.e. `phys_base` on x86_64
2. The KASLR offset (i.e. KERNELOFFSET)

Without this information, a kernel debugger won't be able to do much. In order to support this, we propose extending the gdbstub protocol with a new query type, which returns the Linux kernel vmcoreinfo note. The vmcoreinfo note contains all of the above information and more.

## Protocol Changes

According to the [GDB Serial Protocol: General Query Packets](https://sourceware.org/gdb/current/onlinedocs/gdb.html/General-Query-Packets.html#General-Query-Packets) document:

> Packets starting with ‘q’ are general query packets

And:

> The names of custom vendor packets should use a company prefix, in lower case, followed by a period. For example, packets designed at the Acme Corporation might begin with ‘qacme.foo’ (for querying foos) or ‘Qacme.bar’ (for setting bars).

It stands to reason that for Linux kernel specific debugging information, we should adopt a prefix of `linux.`, and for this specific note, we should use `linux.vmcoreinfo`. So we propose adding the following query:

`q linux.vmcoreinfo`

The response will be of the form:

`Q linux.vmcoreinfo VMCOREINFO-DATA`

Where `VMCOREINFO-DATA` is encoded in hexadecimal (2 hexadecimal characters per byte). The current maximum size of a vmcoreinfo note is 4096 bytes, so a worst-case estimate for this is a response of a bit over 8192 bytes. Here's the worst case transmission time for this message:

- 9600 baud 8n1: 8.5s
- 115200 baud 8n1: 1.4s
- normal QEMU gdbstub connections: ???

It may be possible to reduce this with compression or with a more efficient encoding scheme that's not as common with the gdbstub protocol. For instance, [base64](https://en.wikipedia.org/wiki/Base64) would still be 7-bit clean, and there are even more efficient options if the connection is assumed to be 8-bit clean.

While vmcoreinfo can be compressed, it's best to avoid unnecessary complexity in this protocol, so that it can be easily implemented by the kernel and other interested projects. The existing compressio options in gdbstub are run-length compression, which is not expected to reduce the size by much.

## Anticipated Changes

### GDB

Add support for executing this query command via a GDB command like `info vmcoreinfo` or something similar.

### QEMU

Implement support for this query command which relies on the [VmCoreInfo device](https://www.qemu.org/docs/master/specs/vmcoreinfo.html).

### Linux

Implement support for this query command in the kgdb gdb stub based on the built-in vmcoreinfo.

### drgn

Add client support for this query command as part of the gdbstub support feature for kernel targets.