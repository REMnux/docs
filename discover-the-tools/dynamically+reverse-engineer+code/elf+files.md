---
description: Debuggers and tracers on REMnux for running and observing Linux ELF malware, including GDB, edb, ltrace, and strace.
---

# ELF Files

## GNU Project Debugger

Multi-language debugger.

**Website**: [https://www.sourceware.org/gdb/](https://www.sourceware.org/gdb/)\
**Author**: [https://www.gnu.org/software/gdb/committee/](https://www.gnu.org/software/gdb/committee/)\
**License**: GNU General Public License (GPL): [https://www.sourceware.org/gdb/download/onlinedocs/gdb.html#Summary](https://www.sourceware.org/gdb/download/onlinedocs/gdb.html#Summary)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.packages.gdb](https://github.com/REMnux/salt-states/blob/master/remnux/packages/gdb.sls)

## edb

An AArch32/x86/x86-64 debugger, well suited for debugging ELF files.

**Website**: [https://github.com/eteran/edb-debugger](https://github.com/eteran/edb-debugger)\
**Author**: Evan Teran: [https://github.com/eteran](https://github.com/eteran)\
**License**: GNU General Public License (GPL) v2: [https://github.com/eteran/edb-debugger/blob/master/COPYING](https://github.com/eteran/edb-debugger/blob/master/COPYING)\
**Available on**: Intel/AMD (amd64) only\
**Alternative on arm64**: Use gdb or radare2 instead.\
**State File**: [remnux.packages.edb-debugger](https://github.com/REMnux/salt-states/blob/master/remnux/packages/edb-debugger.sls)

## ltrace

Trace library calls and signals.

**Website**: [https://ltrace.org](https://ltrace.org)\
**Author**: Juan Cespedes\
**License**: GNU General Public License (GPL) v2: [https://gitlab.com/cespedes/ltrace/-/blob/master/COPYING](https://gitlab.com/cespedes/ltrace/-/blob/master/COPYING)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.packages.ltrace](https://github.com/REMnux/salt-states/blob/master/remnux/packages/ltrace.sls)

## strace

Trace process' system calls and signals.

**Website**: [https://strace.io](https://strace.io)\
**Author**: Paul Kranenburg, Branko Lankester, Rick Sladkey, etc.\
**License**: GNU General Public License v2.1+: [https://gitlab.com/strace/strace/blob/master/COPYING](https://gitlab.com/strace/strace/blob/master/COPYING)\
**Available on**: Intel/AMD (amd64) and ARM (arm64)\
**State File**: [remnux.packages.strace](https://github.com/REMnux/salt-states/blob/master/remnux/packages/strace.sls)
