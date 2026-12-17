# Processor_Design

A software model of **RISC201**, a 32-bit RISC processor, written in C++. It includes an assembler and disassembler, 4-stage and 6-stage pipelines, three interchangeable control units (hardwired, horizontal microcode, vertical microcode), a hand-built ALU with an IEEE-754 floating-point unit, and an interactive terminal called **P.E.K.K.A.** for loading, running and debugging programs.

```
 ____  _____ _  __ _  __    _
|  _ \| ____| |/ /| |/ /   / \
| |_) |  _| | ' / | ' /   / _ \
|  __/| |___| . \ | . \  / ___ \
|_|   |_____|_|\_\|_|\_\/_/   \_\
RISC201 processor terminal
```

## Highlights

- **RISC201 ISA**: 25 instructions, fixed 32-bit encoding, 32 registers, 4096 words of data memory.
- **Two pipelines** on one cycle-accurate engine: 4-stage (`IF ID EX/MEM WB`) and 6-stage (`IF ID RR EX MEM WB`), with data forwarding and a 2-bit branch predictor backed by a branch target buffer.
- **Three control units**, selectable at power-on: hardwired, horizontal microprogrammed (70-bit words) and vertical microprogrammed (45-bit words), all running the same 196-word microprogram.
- **Gate-level style ALU**: Han-Carlson parallel-prefix adder, radix-4 Booth + Wallace-tree multiplier, non-restoring divider, logarithmic barrel shifter.
- **IEEE-754 binary32 FPU**: dual-path adder, Booth + 4:2 compressor multiplier, Goldschmidt divider with exact correction, round-to-nearest-even, subnormals supported.
- **Precise exceptions** with defined cause codes, plus stack overflow / underflow protection.
- **Debuggers**: step through instructions, pipeline state, or individual micro-instructions with the micro-PC.
- **Automatic stack handling**: push/pop pseudo-instructions and generated save/restore code around function calls.

## Repository layout

```
Processor_Design/
├── PekkaMain.cpp          # entry point (single translation unit, includes everything)
├── include/               # headers: ISA, machine state, pipeline, ALU, micro units, stack helpers
├── src/                   # implementation: assembler, disassembler, loader, pipelines,
│                          #   ALU/FPU, control units, microcode, debuggers, CLI
├── tests/                 # program input and generated files (see "Working files")
└── docs/
    ├── RISC201_Processor_Design_Report.pdf
    ├── Alu.MD             # integer ALU and FPU design
    ├── Pipelines.MD       # 4/6-stage pipelines, hazards, prediction, exceptions
    ├── Microcode.MD       # micro control units, microprogram, micro-PC debugger
    └── figures/           # SVG diagrams used by the docs
```

## Building

The whole simulator is a single translation unit, so one compile command is enough:

```bash
g++ -std=c++17 -O2 PekkaMain.cpp -o pekka
```

It builds on Linux with g++ and uses the Windows console API only when compiled on Windows (the repository's VS Code config targets MSYS2 `g++` on Windows). `*.exe` and `*.out` files are git-ignored.

## Quick start

**Run `pekka` from the repository root.** It reads and writes files under `tests/` using relative paths.

1. Write your program in `tests/assembly_program.txt`. The file currently holds a recursive factorial of 7.
2. Start the terminal and run the usual sequence:

```text
$ ./pekka
pekka@risc201:~$ start
pipeline stages? [4 | 6] 6
control unit? [hardwired | horizontal | vertical] hardwired
[ OK ] processor started (32 registers, 4096 words of data memory)
pekka@risc201:~$ load
pekka@risc201:~$ assemble
pekka@risc201:~$ execute
[ OK ] execution finished
  instructions 206    clocks 232    CPI 1.13
  data-hazard stalls 0    branches 24    mispredicted 7 (accuracy 70.8%)    squashed 21    control-path bubbles 0
```

The numbers above are what the bundled factorial program produces on the 6-stage pipeline with hardwired control.

### Terminal commands

| Command | What it does |
|---|---|
| `start` | Power on. Asks for the pipeline depth (`4` or `6`) and control unit (`hardwired`, `horizontal`, `vertical`). |
| `load` | Read `tests/assembly_program.txt`, strip comments and extra spaces, expand stack helpers. |
| `assemble` | Turn the loaded program into 32-bit machine code. |
| `disassemble` | Turn the machine code back into assembly. |
| `execute` | Run the whole program and print statistics. |
| `debug` | Step through the program on the configured pipeline. |
| `microdebug` | Step the micro control unit one micro-instruction at a time (horizontal or vertical only). |
| `config` | Show the current configuration. |
| `clear`, `help`, `exit` | Clear the screen, list commands, leave. |

The CLI always uses forwarding and the 2-bit predictor; only the pipeline depth and control unit are selectable.

With **horizontal or vertical** control, `execute` runs the program on the micro control unit's own data path (one micro-instruction per clock, no pipeline) and reports instructions, micro-instructions, clocks and CPI.

### Debugger commands

| `debug` | |
|---|---|
| `step`, `step <n>` | Execute the next instruction / next *n* instructions |
| `first <n>` | Restart and execute the first *n* instructions |
| `registers`, `memory`, `stack`, `state` | Inspect registers and flags, non-zero memory, the stack frame, or `pc` and the next instruction |

| `microdebug` | |
|---|---|
| `ustep [n]` | Execute *n* micro-instructions (default 1) |
| `step [n]` | Execute *n* whole instructions |
| `run`, `restart` | Run to the end / reset to the start |
| `state`, `uregs`, `registers`, `memory`, `stack` | Inspect micro-PC, micro-registers and architectural state |
| `listing`, `words` | Show the control memory (micro-PC marked `=>`) / toggle the encoded control words |

## The RISC201 assembly language

- Comments start with `//`. Labels are written `.name:`. Execution starts at `.main:` (or at the first instruction if there is none).
- Registers are `r0`…`r31`. `r0` is always 0, `ra` = `r1` (return address), `sp` = `r2` (stack pointer). `r26`…`r31` are the floating-point registers.
- Operands are space-separated (no commas). The last operand of an ALU instruction can be a register or a decimal immediate.

| Group | Instructions | Form |
|---|---|---|
| Arithmetic | `add` `sub` `mul` `div` `mod` | `add rd rs1 rs2\|imm` |
| Logic | `and` `or` `xor` | `and rd rs1 rs2\|imm` |
| Shifts | `lsl` `lsr` `asr` | `lsl rd rs1 rs2\|imm` |
| Move | `mov` `movu` `movh` `not` | `mov rd rs2\|imm` |
| Compare | `cmp` | `cmp rs1 rs2\|imm` (the only instruction that sets flags) |
| Memory | `ld` `st` | `ld rd offset[rs1]` |
| Branch | `beq` `bgt` `bsm` `b` | `beq .label` (equal / greater / smaller / always) |
| Calls | `call` `ret` | `call .label`, `ret` |
| Other | `nop` | |

Encoding (32 bits): `opcode(5) | I(1) | rd(5) | rs1(5) | imm(16)` or `... | rs2(5) | 0(11)` for register form; branches are `opcode(5) | pc-relative offset(27)`. Flags are Z, N, O, C.

Example, sum of 1 to 10:

```
.main:
mov r6 0
mov r7 1
mov r8 11
.loop:
add r6 r6 r7
add r7 r7 1
cmp r7 r8
bsm .loop
st r6 0[r9]
nop
```

### Functions and the stack

The stack is a full-descending region of data words 3072…4095 with `sp` starting at 4096. On `load`, a stack preprocessor adds `push rX` / `pop rX` support, saves and restores `ra` at function entry and exit, and wraps each `call` with save/restore code for the caller's registers (`r31` is the return-value register and is not saved). See `tests/asmbly_op2.txt` for a recursive factorial written without any manual stack code, and `tests/t_asmblr.txt` for what it expands to.

### Exceptions

On a fault the processor stops, writes `R4 = cause` and `R5 = index of the faulting instruction`, and never lets a younger instruction change state.

| Code | Cause |
|---|---|
| 1 | Illegal opcode / bad instruction word |
| 2 | Integer divide or modulo by zero |
| 3 | Data address outside memory |
| 4 | Stack overflow |
| 5 | Stack underflow |
| 6 | Stack pointer corruption |
| 7 | Stack address violation |

## Architecture notes

| Area | Summary | Details |
|---|---|---|
| Pipelines | In-order, cycle-accurate. Branches resolve in EX; misprediction penalty is 3 clocks (6-stage) or 2 (4-stage). Forwarding removes back-to-back RAW stalls; only load-use costs a clock on the 6-stage. | `docs/Pipelines.MD` |
| Control | Hardwired AND-gate decode, or a microprogram in a 1024-word control memory (horizontal 70-bit / vertical 45-bit words, the latter adding one decode clock after flushes). | `docs/Microcode.MD` |
| ALU / FPU | One shared Han-Carlson adder serves the integer datapath and the FPU. FPU is selected when `add`/`sub`/`mul`/`div` in register form use two float registers. | `docs/Alu.MD` |

The full write-up is in `docs/RISC201_Processor_Design_Report.pdf`.

## Working files

The CLI generates these in `tests/` each time you use it:

| File | Produced by | Contents |
|---|---|---|
| `t_asmblr.txt` | `load` | Cleaned source after stack expansion |
| `o_asmblr.txt` | `assemble` | Machine code, one 32-bit word per line |
| `o_disasmblr.txt` | `disassemble` | Assembly regenerated from the machine code |

`tests/asmbly_op1.txt` (sum of 1 to 10) and `tests/asmbly_op2.txt` (recursive factorial) are ready-made programs you can copy into `assembly_program.txt`.

## Known limitations

- Only `cmp` updates flags, so integer overflow from `add`/`sub` is not visible to programs.
- After an exception the machine halts; there is no handler dispatch or return-from-exception instruction.
- Every ALU operation takes one execute clock; there is no multi-cycle timing model for the divider or FPU.
- The FPU has no conversions, compare, rounding modes or exception flags.

## Team

Built for **CSC-201 Computer Organization and Architecture**, Autumn 2026.

| Name | Roll number |
|---|---|
| PREMKUMAR RAHANGDALE | 25114072 |
| NANDISH MEHRA | 25114061 |
| MAHENDRA KALA | 25114056 |
| GAURAV LAMBA | 25114037 |
| KANISHK SINGH | 25114049 |
| SHREY PAWAN AGARWAL | 25114086 |
