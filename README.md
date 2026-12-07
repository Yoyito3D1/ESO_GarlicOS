# GARLIC 2.0: a multitasking OS for the Nintendo DS

GARLIC is a small educational operating system that runs on the Nintendo DS (ARM946E-S). This repo
holds my **process manager, written in ARM assembly**: round-robin scheduling on every vertical
blank, context switching between user and system modes, delayed processes, per-process CPU usage
and binary semaphores.

University project for Estructura de Sistemes Operatius, Universitat Rovira i Virgili.

## Features

- Up to 15 user processes plus the OS itself, each in its own slot ("zócalo") with a PCB and a
  512-byte stack.
- Preemptive round-robin scheduling: the VBlank interrupt (60 Hz) saves the running process and
  restores the next one in the READY queue.
- `GARLIC_delay(n)`: a process sleeps for `n` seconds in a DELAY queue and goes back to READY
  when its tick count reaches zero.
- CPU usage per process, recomputed once a second by a `TIMER0` interrupt and drawn in a process
  table on the second screen.
- Process creation (`_gp_crearProc`), normal termination and forced kill (`_gp_matarProc`), which
  removes a process from whichever queue it is in.
- 8 binary semaphores exposed to programs as `GARLIC_wait` / `GARLIC_signal`.
- User programs are separate ELF files loaded at run time from the cartridge's NitroFS file
  system (`nitrofiles/Programas/`).
- A demo in `main.c`: press **A** to start three `HOLA` processes, or **B** to start three
  `PONG` processes, then watch the OS kill them and report CPU usage.

## How it works

```
 user program (HOLA.elf, PONG.elf, ...)
   │ GARLIC_printf(), GARLIC_delay(), GARLIC_wait() ...   GARLIC_API.s
   │ ldr pc, [r4, #n] with r4 = 0
   ▼
 API vector at address 0 (garlic_vectors.s) ──▶ _ga_* routines (garlic_itcm_api.s)
                                                   │
 VBlank IRQ ──▶ _gp_IntrMain ──▶ _gp_rsiVBL ───────┤ scheduler, queues, PCBs
 TIMER0 IRQ ──▶ _gp_rsiTIMER0 (CPU %)              │ (garlic_itcm_proc.s)
                                                   ▼
                                     _gd_pcbs[16], _gd_qReady, _gd_qDelay (garlic_dtcm.s)
```

On every VBlank, `_gp_rsiVBL`:

1. Decrements the tick counters in the DELAY queue and moves expired processes to READY
   (`_gp_actualizarDelay`).
2. Increments the global tick count. If nothing is READY, the current process keeps running.
3. Saves the interrupted process (`_gp_salvarProc`): copies the registers the BIOS pushed on the
   IRQ stack onto the process's own stack in system mode, and stores `SP`, `PC` and `SPSR` in its
   PCB. A process that has just called `GARLIC_delay` or blocked on a semaphore is flagged by bit
   31 of `_gd_pidz` and is not put back in READY.
4. Restores the first READY process (`_gp_restaurarProc`): the reverse copy, then shifts the
   queue.
5. Adds one work tick to the process that now runs, which `TIMER0` later turns into a percentage.

A new process gets a hand-built stack frame: 12 zeroed registers, its argument in `r0`, and
`_gp_terminarProc` as the return address, so returning from `_start` ends the process cleanly.

## Design decisions and what I learned

**System calls through a fixed jump table.** Programs are compiled and linked on their own
(`arm-none-eabi-ld --emit-relocs`), so they cannot link against OS symbols. Instead each API stub
loads `r4 = 0` and jumps through the address table that `garlic_vectors.s` places at address 0.
Adding a call, such as `wait` and `signal`, means one new table entry and one new stub.

**Interrupts off around shared queues.** `_gp_inhibirIRQs` / `_gp_desinhibirIRQs` clear and set
the `IME` bit while `_gp_retardarProc`, `_gp_matarProc`, `_gp_terminarProc` and the semaphore
routines change the READY or DELAY queues, so the VBlank handler cannot switch processes in the
middle of an update.

**Packed state.** A DELAY entry is one word: slot in the top 8 bits, remaining ticks in the low
16. `_gd_pidz` packs the PID (top 28 bits) and the slot (low 4 bits), and its bit 31 marks "do not
requeue". Most of the scheduler code is masking and shifting these words, which taught me to keep
a register map in the comments of every routine.

**Hot code in fast memory.** Interrupt and scheduler code lives in the `.itcm` section and the
system data in `.dtcm`, the DS's tightly coupled memories, since the scheduler runs 60 times a
second.

## Run it locally

You need devkitPro with devkitARM and libnds, and the DeSmuME emulator. The Makefiles expect the
`DEVKITPRO`, `DEVKITARM` and `DESMUME` environment variables.

```
cd GARLIC_API && make                 # GARLIC_API.o, linked into every program
cd ../GARLIC_Progs/HOLA && make       # HOLA.elf (same for PONG, XF_5, ...)
cp HOLA.elf ../../GARLIC_OS/nitrofiles/Programas/
cd ../../GARLIC_OS && make run        # builds GARLIC_OS.nds and opens it in DeSmuME
```

`HOLA.elf`, `PONG.elf` and `XF_5.elf` are already in `nitrofiles/Programas/`, so the programs
only need rebuilding after a change. `make debug` opens the ROM in DeSmuME's GDB stub with Insight
attached. A built `GARLIC_OS.nds` is also in the repo and can be opened directly in an emulator.

## Project structure

```
GARLIC_OS/
  source/garlic_itcm_proc.s   scheduler, context switch, delays, kill, CPU usage, semaphores
  source/garlic_itcm_api.s    API routines called by user programs
  source/garlic_itcm_sys.s    number formatting, process table on the second screen
  source/garlic_dtcm.s        PCBs, queues, stacks, semaphores
  source/garlic_vectors.s     API jump table at address 0
  source/main.c               demo: load HOLA or PONG and run three copies
  obj_files/                  prebuilt memory (ELF loader) and graphics modules
  nitrofiles/Programas/       user programs loaded at run time
GARLIC_API/                   API header and assembly stubs for programs
GARLIC_Progs/                 test programs: HOLA, PONG, XF_5 (Vigenère cipher), CRON, DESC, LABE, PRNT, BORR
```
