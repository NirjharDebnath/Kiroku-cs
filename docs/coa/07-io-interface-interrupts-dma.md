# 07. I/O Interface, Interrupts & DMA

In modern computer architectures, the processor and main memory subsystem cannot operate in isolation; they must communicate with a diverse spectrum of peripheral Input/Output (I/O) devices—ranging from slow electromechanical peripherals (keyboards, mice, serial sensors) to ultra-high-speed streaming hardware (NVMe solid-state drives, Gigabit/100-Gigabit Ethernet controllers, GPUs). 

Managing data transfers across this spectrum introduces three fundamental engineering challenges:

1. **Operating Speed Disparity**: Processor clock frequencies operate in gigahertz ($10^9\text{ Hz}$, nanosecond scale), system memory operates in hundreds of megahertz ($10^8\text{ Hz}$), whereas peripheral devices operate across vastly disparate timescales—from milliseconds ($10^{-3}\text{ s}$) in mechanical disks to microseconds ($10^{-6}\text{ s}$) in network interfaces.
2. **Synchronization & Timing**: CPU execution is strictly synchronous and driven by the internal core clock, whereas external peripheral events occur asynchronously and unpredictably.
3. **Data Format & Word Length Mismatch**: Peripherals stream data in serial bitstreams, 8-bit ASCII characters, or custom block sizes, whereas CPU data paths operate on 32-bit or 64-bit parallel words.

To reconcile these differences, computer architectures implement specialized **I/O Interface Units**, supported by three classical data transfer mechanisms: **Programmed I/O**, **Interrupt-Driven I/O**, and **Direct Memory Access (DMA)**.

---

## 1. The I/O Interface Architecture

An **I/O Interface** (or device controller) is a dedicated hardware module interposed between the system bus (CPU/memory) and the peripheral device. It decouples the CPU from device-specific electrical characteristics, control protocols, and timing constraints.

```mermaid
flowchart TD
    subgraph HostSystem["Host Processor & Memory Subsystem"]
        direction TB
        CPU["<b>Central Processing Unit (CPU)</b><br/>Executes Instructions & Coordinates Transfers"]
        MEM["<b>Main Memory (RAM)</b><br/>Source / Destination of Data Blocks"]
    end

    subgraph SystemBus["System Tri-State Bus"]
        direction TB
        ABUS["<b>Address Bus</b> (Uni-directional from CPU/DMA)"]
        DBUS["<b>Data Bus</b> (Bi-directional Data / Vectors)"]
        CBUS["<b>Control Bus</b> (MEMR, MEMW, IOR, IOW, INTR, INTA)"]
    end

    subgraph IOInterface["I/O Interface Module (Device Controller)"]
        direction TB
        DEC["<b>Address Decoder Logic</b><br/>Decodes Port Address & Asserts CS"]
        CTRL_REG["<b>Control Register</b><br/>Holds Command Words (Mode, Direction)"]
        STAT_REG["<b>Status Register</b><br/>Flags: Ready, Busy, Error, Interrupt"]
        DATA_IN["<b>Data Input Buffer (DBR_IN)</b><br/>Latches Data from Peripheral"]
        DATA_OUT["<b>Data Output Buffer (DBR_OUT)</b><br/>Latches Data from CPU Data Bus"]
    end

    subgraph Peripheral["External Peripheral"]
        direction TB
        DEV["<b>I/O Peripheral Device</b><br/>Transducer / Controller / Transceiver"]
    end

    CPU <--> ABUS & DBUS & CBUS
    MEM <--> ABUS & DBUS & CBUS
    ABUS --> DEC
    CBUS <--> CTRL_REG & STAT_REG
    DBUS <--> DATA_IN & DATA_OUT
    DEC --> CTRL_REG & STAT_REG & DATA_IN & DATA_OUT
    DATA_IN & DATA_OUT <--> DEV
    CTRL_REG & STAT_REG <--> DEV
```

### 1.1 Internal Registers of an I/O Interface
Every standard I/O interface chip contains four core addressable registers:

- **Data Input Register (Data-In Buffer)**: A temporary latch holding data received from the external peripheral until the CPU or DMA controller reads it over the system data bus.
- **Data Output Register (Data-Out Buffer)**: A temporary latch holding data delivered from the CPU data bus until the peripheral is ready to accept and transmit it.
- **Status Register**: A read-only register containing bit flags reflecting the current state of the peripheral and interface:
  - $\text{Busy Flag}$: Set ($1$) when the device is executing an internal command.
  - $\text{Ready / Data Ready (DR) Flag}$: Set ($1$) when input data is latched in the buffer or when output buffer is empty and ready for new data.
  - $\text{Error Flag}$: Set ($1$) upon detecting parity, framing, overrun, or transmission errors.
  - $\text{Interrupt Request (IRQ) Flag}$: Set ($1$) when an unmasked interrupt condition is pending.
- **Control Register**: A write-only register written by the CPU to configure device operating modes, baud rates, parity options, and to enable or disable interrupt generation.

---

## 2. I/O Addressing Schemes: Memory-Mapped vs Isolated I/O

To read from or write to an I/O interface register, the CPU must specify its address. Architectures employ one of two fundamental addressing models: **Memory-Mapped I/O (MMIO)** or **Isolated (Port-Mapped) I/O (PMIO)**.

```mermaid
flowchart TD
    subgraph MMIO["Memory-Mapped I/O (Unified Space)"]
        direction TB
        M_SPACE["<b>Single 32-bit Address Space ($2^{32} = 4\text{ GB}$)</b>"]
        M_RAM["Physical RAM Addresses<br/>0x0000_0000 to 0xEFFF_FFFF (3.75 GB)"]
        M_IO["I/O Device Ports<br/>0xF000_0000 to 0xFFFF_FFFF (0.25 GB)"]
        M_SPACE --- M_RAM
        M_SPACE --- M_IO
        M_SIG["<b>Control Signals:</b> MEMR, MEMW only<br/><b>Instructions:</b> LOAD, STORE, MOV, ADD"]
    end

    subgraph PMIO["Isolated / Port-Mapped I/O (Dual Spaces)"]
        direction TB
        P_MEM["<b>Memory Address Space ($2^{32} = 4\text{ GB}$)</b><br/>0x0000_0000 to 0xFFFF_FFFF (Full 4 GB RAM)"]
        P_IO["<b>I/O Port Address Space ($2^{16} = 64\text{ KB}$)</b><br/>Port 0x0000 to Port 0xFFFF"]
        P_SIG["<b>Control Signals:</b> MEMR, MEMW, IOR, IOW (via M/IO pin)<br/><b>Instructions:</b> Dedicated IN, OUT only"]
    end
```

### 2.1 Memory-Mapped I/O (MMIO)
In Memory-Mapped I/O, the processor treats I/O device registers as if they were standard memory locations. Memory words and I/O registers share a **single, unified physical address space**.

1. **Address Space Sharing**: If the processor has an $n$-bit address bus, the total addressable space is $2^n$ bytes. A designated subset of these addresses is allocated to physical RAM/ROM, while the remaining addresses are reserved for I/O interface registers.
2. **Control Signals**: The system bus requires only two memory transfer control lines:
   - $\overline{\text{MEMR}}$ (Memory Read): Activated when reading from either RAM or an I/O input register.
   - $\overline{\text{MEMW}}$ (Memory Write): Activated when writing to either RAM or an I/O output register.
   No separate I/O read or write control lines exist.
3. **Instruction Set & Addressing Modes**: Any machine instruction capable of referencing memory can read, write, or manipulate I/O registers directly:
   - `MOV R1, [0xFF00]` reads from I/O port `0xFF00`.
   - `ADD R1, [0xFF02]` directly adds the content of I/O port `0xFF02` to register `R1` without an intermediate transfer.
   - All complex memory addressing modes (Base-Register, Indexed, Auto-increment, Indirect) apply seamlessly to I/O ports.
4. **Hardware Cost & Address Cannibalization**:
   - Because I/O registers occupy addresses in the physical memory map, the maximum usable RAM capacity is reduced by the number of allocated I/O addresses:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \text{Usable RAM Capacity} = 2^n - N_{\text{IO\_Addresses}} $$
</div>

   - Full address decoding requires checking all $n$ address lines, increasing decoder logic complexity.
5. **Architectural Implementations**: ARM, RISC-V, MIPS, Motorola 68000, and modern PCI Express (PCIe) Memory-Mapped BARs.

---

### 2.2 Isolated / Port-Mapped I/O (PMIO)
In Isolated I/O, physical memory and I/O devices inhabit **completely independent address spaces**.

1. **Address Space Separation**: An address $X$ in the memory space refers to a cell in RAM, whereas the identical numerical address $X$ in the I/O space refers to an entirely distinct I/O port register.
2. **Control Lines & the $M/\overline{\text{IO}}$ Pin**: The processor provides dedicated control lines to differentiate memory accesses from I/O accesses. In architectures like Intel x86 and 8085, the CPU provides a control pin ($M/\overline{\text{IO}}$ or $IO/\overline{M}$):
   - When $M/\overline{\text{IO}} = 1$, the bus cycle references memory, activating $\overline{\text{MEMR}}$ or $\overline{\text{MEMW}}$.
   - When $M/\overline{\text{IO}} = 0$, the bus cycle references an I/O port, activating $\overline{\text{IOR}}$ or $\overline{\text{IOW}}$.
3. **Dedicated Instructions**: Memory instructions (`MOV`, `LOAD`, `STORE`) cannot access I/O ports. Transfers between CPU and I/O require dedicated machine instructions:
   - `IN Accumulator, Port_Address`: Copies data from the specified I/O port into the CPU accumulator register.
   - `OUT Port_Address, Accumulator`: Copies data from the CPU accumulator register to the specified I/O port.
4. **Addressing Mode Restrictions**: I/O addresses in PMIO are typically limited to direct 8-bit or 16-bit constants (e.g., ports $0\text{ to }255$, or up to $65,535$ via register `DX` in x86). Arithmetic operations cannot be performed directly on port operands in memory; data must first be moved into a CPU register.
5. **Preservation of RAM Space**: Physical RAM capacity is not compromised. The entire $2^n$ memory space is available for main memory.
6. **Architectural Implementations**: Intel x86 (IA-32), Intel 8085/8086, Zilog Z80.

---

### 2.3 Comprehensive Comparison: MMIO vs PMIO

| Architectural Parameter | Memory-Mapped I/O (MMIO) | Isolated / Port-Mapped I/O (PMIO) |
| :--- | :--- | :--- |
| **Address Space Structure** | Single, unified address space for RAM and I/O. | Dual, strictly partitioned address spaces. |
| **Maximum Usable RAM** | Cannibalized: $2^n - N_{\text{IO}}$. | Full capacity preserved: $2^n$ bytes. |
| **System Control Lines** | 2 lines: $\overline{\text{MEMR}}, \overline{\text{MEMW}}$ (no I/O lines). | 4 lines: $\overline{\text{MEMR}}, \overline{\text{MEMW}}, \overline{\text{IOR}}, \overline{\text{IOW}}$ (or $M/\overline{\text{IO}}$ line). |
| **Instruction Repertoire** | Universal: `LOAD`, `STORE`, `MOV`, `ADD`, `TEST`, etc. | Restricted: Dedicated `IN` and `OUT` only. |
| **Arithmetic on I/O Ports** | Permitted: `ADD [Port], R1` executes directly. | Forbidden: Must execute `IN ACC, Port` then `ADD ACC, R1`. |
| **Addressing Modes** | Full rich set: Indexed, Indirect, Displacement, Base. | Highly restricted: Direct 8/16-bit or Register Indirect. |
| **Address Bus Width Used** | Full address bus (all $n$ lines). | Often reduced address bus (e.g., lower 8 or 16 bits). |
| **Address Decoder Hardware** | High complexity: Must decode wide addresses ($n$ lines). | Low complexity: Decodes narrow addresses (8/16 lines). |
| **Memory Protection Mechanisms** | Unified MMU page tables can protect I/O pages. | Requires specialized CPU privilege levels / I/O permission bitmaps. |

---

### 2.4 Address Decoding Logic for I/O Interfaces

To prevent multiple devices from driving the data bus simultaneously (bus contention), each I/O interface incorporates an **Address Decoder**. The decoder samples the system address bus and asserts the active-low Chip Select ($\overline{\text{CS}}$) pin of the target interface only when a designated address pattern is present.

```mermaid
flowchart TD
    subgraph AddressBusSplit["Address Bus Partitioning (16-bit System Bus)"]
        direction TB
        HIGH["<b>Higher Address Lines: $A_{15} \dots A_2$ (14 lines)</b><br/>Identify Device Interface Module"]
        LOW["<b>Lower Address Lines: $A_1, A_0$ (2 lines)</b><br/>Select Internal Device Register"]
    end

    subgraph DecoderCircuit["Address Decoding Logic (74LS138 3-to-8 Decoder)"]
        direction TB
        DEC["<b>74LS138 Decoder</b><br/>Inputs: $A_{15}, A_{14}, A_{13}$<br/>Enables: $\overline{G_{2A}}, \overline{G_{2B}}, G_1$ driven by $A_{12} \dots A_2$"]
        CS_OUT["Asserts Active-Low $\overline{\text{CS}}$ Signal"]
    end

    subgraph InternalSelection["Internal Register Demultiplexing"]
        direction TB
        MUX["$A_1 A_0 = 00 \implies$ Data In / Data Out Buffer<br/>$A_1 A_0 = 01 \implies$ Control Register<br/>$A_1 A_0 = 10 \implies$ Status Register<br/>$A_1 A_0 = 11 \implies$ Reserved / Scratchpad"]
    end

    HIGH --> DEC --> CS_OUT --> InternalSelection
    LOW --> InternalSelection
```

#### Full vs Partial Address Decoding
- **Full Address Decoding**: Every address bit on the bus is explicitly connected to either the decoder inputs, enable pins, or register-select lines. Each physical I/O register corresponds to exactly **one unique address**.
- **Partial Address Decoding**: To reduce gate count, higher-order address lines are left unconnected ("don't care", $X$). If $k$ address lines are unmapped, the device responds to $2^k$ duplicate addresses in the memory map. These duplicate aliases are called **foldback memory** or **shadow addresses**.

!!! warning "⚠️ Common Exam Trap: Foldback Memory Aliasing"
    If a system has a 16-bit address bus ($A_{15}\dots A_0$) and an I/O port decoder only checks lines $A_{15}\dots A_8$, leaving lines $A_7\dots A_2$ floating/unconnected, the number of unused address lines is $u = 6$.
    
    The number of shadow addresses mapping to that single physical port is:
    
    $$ N_{\text{shadow}} = 2^u = 2^6 = 64 \text{ duplicate addresses} $$
    
    Writing to any of these 64 addresses alters the exact same hardware register!

---

## 3. Data Transfer Schemes

Data transfer between the central processing unit, main memory, and external peripheral interfaces is classified into three fundamental architectural strategies:

```mermaid
flowchart TD
    subgraph TransferTaxonomy["Data Transfer Classification"]
        direction TB
        PIO["<b>1. Programmed I/O</b><br/>CPU-controlled polling loop<br/>Busy-waiting / 100% CPU lock"]
        INTR_IO["<b>2. Interrupt-Driven I/O</b><br/>Asynchronous device notification<br/>CPU interrupted only when ready"]
        DMA_IO["<b>3. Direct Memory Access (DMA)</b><br/>Hardware controller bypasses CPU<br/>High-speed direct RAM transfers"]
    end
```

---

## 4. Programmed I/O (Polling / Busy-Waiting)

In **Programmed I/O (PIO)**, all data movements between peripheral interface registers and main memory are performed under the direct, continuous control of the CPU executing an I/O program.

```mermaid
flowchart TD
    direction TB
    START(["Start I/O Transfer"]) --> ISSUE["CPU issues read/write command<br/>to I/O Control Register"]
    ISSUE --> READ_STAT["CPU reads I/O Status Register"]
    READ_STAT --> CHECK{"Is Ready Bit Set?<br/>(Status = 1?)"}
    CHECK -- No --> WAIT["Busy-Waiting Loop (Polling)<br/>CPU wastes instruction cycles"]
    WAIT --> READ_STAT
    CHECK -- Yes --> TRANSFER["CPU reads/writes Data Register<br/>($R \leftarrow \text{Data Buffer}$)"]
    TRANSFER --> STORE_MEM["CPU writes/reads Main Memory<br/>($M[\text{Addr}] \leftarrow R$)"]
    STORE_MEM --> COUNT{"More Data<br/>to Transfer?"}
    COUNT -- Yes --> ISSUE
    COUNT -- No --> FINISH(["Transfer Complete"])
```

### 4.1 Execution Sequence & Assembly Polling Loop
Consider reading a block of characters from a serial keyboard interface in Programmed I/O:

```assembly
; Programmed I/O Polling Loop Routine (x86-style assembly)
POLL_LOOP:
    IN   AL, STATUS_PORT    ; Read device status byte into accumulator
    TEST AL, 00000001b      ; Test bit 0 (Ready / Data Ready flag)
    JZ   POLL_LOOP          ; If Ready == 0, jump back and poll again (busy-wait)
    IN   AL, DATA_PORT      ; Device is ready! Read character into AL
    MOV  [EDI], AL          ; Store character into memory destination buffer
    INC  EDI                ; Increment memory pointer
    DEC  ECX                ; Decrement transfer byte count
    JNZ  POLL_LOOP          ; Repeat for remaining bytes
```

### 4.2 Mathematical Analysis of Programmed I/O Overhead
Let:
- $r$: Data generation rate of peripheral (bytes/sec).
- $T_{\text{byte}} = \frac{1}{r}$: Time between successive bytes produced by peripheral.
- $N_{\text{poll}}$: Number of clock cycles in one iteration of the polling loop.
- $f_{\text{cpu}}$: CPU clock frequency (Hz).
- $T_{\text{loop}} = \frac{N_{\text{poll}}}{f_{\text{cpu}}}$: Duration of a single status check loop.

The CPU repeats the polling loop $\frac{T_{\text{byte}}}{T_{\text{loop}}}$ times for every single byte transferred.

$$ \text{Polling Cycles per Byte} = \frac{T_{\text{byte}}}{T_{\text{loop}}} \times N_{\text{poll}} = T_{\text{byte}} \times f_{\text{cpu}} $$

$$ \text{CPU Utilization during I/O} = 100\% $$

!!! danger "⚠️ The Programmed I/O Bottleneck"
    For a keyboard producing 10 characters per second ($r = 10\text{ B/s}$), $T_{\text{byte}} = 100\text{ ms} = 100,000\,\mu\text{s}$. On a $2\text{ GHz}$ CPU ($0.5\text{ ns}$ cycle time), the CPU executes **200,000,000 idle clock cycles** doing nothing but polling a static status bit between every keypress!
    
    This total CPU lock makes Programmed I/O entirely unsuitable for multitasking operating systems or high-throughput peripherals.

---

## 5. Interrupt-Driven I/O

To eliminate the catastrophic waste of processor cycles in polling loops, computer systems implement **Interrupt-Driven I/O**. Instead of the CPU constantly interrogating the peripheral, the peripheral takes the initiative and **asynchronously signals the CPU** only when it requires service.

```mermaid
flowchart TD
    direction TB
    subgraph MainProgramFlow["Normal Instruction Execution Flow"]
        direction TB
        INST1["Instruction $i$"] --> INST2["Instruction $i+1$"]
        INST2 --> INST3["Instruction $i+2$<br/>(Interrupt sampled at cycle boundary)"]
        INST3 -.->|"Control Transfers to ISR"| ISR_ENTRY
        ISR_EXIT -.->|"IRET Restores Context"| INST4["Instruction $i+3$"]
        INST4 --> INST5["Instruction $i+4$"]
    end

    subgraph ISR_Execution["Interrupt Service Routine (ISR)"]
        direction TB
        ISR_ENTRY["<b>Hardware Save Phase:</b><br/>1. Complete current instruction $i+2$<br/>2. Push Flags (PSW) & PC to Stack<br/>3. Disable further interrupts (IE = 0)<br/>4. Fetch Vector Address & Load PC"]
        ISR_ENTRY --> ISR_SAVE["<b>Software Save Phase:</b><br/>Push General Registers ($R_0 \dots R_k$)"]
        ISR_SAVE --> ISR_BODY["<b>Device Service Phase:</b><br/>Read/Write I/O Data Register<br/>Clear Device Ready Flag"]
        ISR_BODY --> ISR_RESTORE["<b>Software Restore Phase:</b><br/>Pop General Registers ($R_k \dots R_0$)"]
        ISR_RESTORE --> ISR_EXIT["<b>Interrupt Return (IRET):</b><br/>Pop PC & PSW, Restore IE"]
    end
```

### 5.1 Comprehensive Taxonomy of Interrupts

```mermaid
flowchart TD
    subgraph InterruptTaxonomy["Interrupt Classification Hierarchy"]
        direction TB
        ALL["<b>System Interrupts</b>"]
        HW["<b>Hardware Interrupts</b><br/>External Electrical Pins"]
        SW["<b>Software Interrupts</b><br/>Internal Processor Events"]
        
        ALL --> HW & SW
        
        MASK["<b>Maskable (INTR)</b><br/>Controlled by IE bit<br/>Ignored when CLI set"]
        NMI["<b>Non-Maskable (NMI)</b><br/>Highest priority<br/>Power failure, RAM parity"]
        HW --> MASK & NMI
        
        TRAP["<b>Exceptions / Traps</b><br/>Divide-by-zero, Page fault,<br/>Invalid opcode, Overflow"]
        SYSCALL["<b>System Calls</b><br/>User $\to$ Kernel switch<br/>INT 0x80, SYSCALL"]
        SW --> TRAP & SYSCALL
        
        VEC["<b>Vectored Interrupt</b><br/>Device supplies vector index<br/>Automatic IVT jump"]
        NONVEC["<b>Non-Vectored Interrupt</b><br/>Fixed hardware entry address<br/>Software polls to find source"]
        MASK --> VEC & NONVEC
    end
```

1. **Hardware vs Software Interrupts**:
   - **Hardware Interrupts**: Asynchronous electrical signals initiated by external hardware devices asserting physical processor pins (`INTR`, `NMI`). Completely decoupled from the instruction stream currently executing in the pipeline.
   - **Software Interrupts (Traps / Exceptions / System Calls)**: Synchronous events generated internally by the CPU execution unit as a direct result of executing an instruction (e.g., division by zero, executing `INT 21h`, memory page fault, breakpoint trap).
2. **Maskable vs Non-Maskable Interrupts**:
   - **Maskable Interrupts (`INTR`)**: Can be enabled or disabled under program control via an internal Interrupt Enable (`IE`) flip-flop. Instructions like `STI` (Set Interrupt) and `CLI` (Clear Interrupt) set or reset this flip-flop. When disabled, the CPU ignores pending requests on these lines.
   - **Non-Maskable Interrupts (`NMI`)**: Cannot be masked or disabled by software. Reserved for catastrophic hardware emergencies: power failure warning, bus parity error, or ECC memory multi-bit corruption.
3. **Vectored vs Non-Vectored Interrupts**:
   - **Non-Vectored Interrupt**: The processor hardwires a single, fixed memory address for all interrupt requests. When an interrupt occurs, the CPU jumps unconditionally to this fixed address. The software routine located there must sequentially poll every connected device's status register to identify which device triggered the request.
   - **Vectored Interrupt**: The interrupting peripheral directly supplies an identification token—an **Interrupt Vector** (either a vector number or a direct memory pointer)—over the data bus during the Interrupt Acknowledge (`\overline{\text{INTA}}`) bus cycle.

---

### 5.2 The Interrupt Vector Table (IVT)

In vectored architectures, the processor maintains an **Interrupt Vector Table (IVT)** (or Interrupt Descriptor Table - IDT) in low memory. Each entry in the IVT stores the starting address of the corresponding Interrupt Service Routine (ISR).

```mermaid
flowchart TD
    direction TB
    DEV["Peripheral asserts INTR"] --> CPU_ACK["CPU asserts INTA pulse"]
    CPU_ACK --> DEV_VEC["Device puts 8-bit Vector $V$ on Data Bus"]
    DEV_VEC --> ADDR_CALC["CPU calculates IVT Pointer:<br/>$\text{Address} = \text{Base} + (V \times S_{\text{entry}})$"]
    ADDR_CALC --> MEM_FETCH["CPU fetches ISR Address from RAM"]
    MEM_FETCH --> JUMP_ISR["PC $\leftarrow$ Memory[Address]<br/>Execution jumps to ISR"]
```

#### Vector Address Calculation Formula
Let:
- $V$: Interrupt Vector Number (e.g., $0 \le V \le 255$).
- $S_{\text{entry}}$: Size of each entry in the table in bytes (e.g., 4 bytes in x86 Real Mode $[CS:IP]$, 8 bytes in 32-bit Protected Mode, 16 bytes in 64-bit Long Mode).
- $\text{IVT}_{\text{base}}$: Base physical address of the vector table (typically `0x0000_0000` or held in Interrupt Table Base Register, `IDTR`).

The physical memory address holding the target ISR pointer is given by:

$$ \boxed{\text{IVT Entry Address} = \text{IVT}_{\text{base}} + (V \times S_{\text{entry}})} $$

???+ example "Step-by-Step Pen & Paper Trace: IVT Address Calculation (Intel x86)"
    In an Intel 8086 processor, the IVT is located at base address `0x00000`. Each vector entry consists of a 2-byte Instruction Pointer ($IP$) followed by a 2-byte Code Segment ($CS$) ($S_{\text{entry}} = 4\text{ bytes}$).
    
    If a peripheral provides interrupt vector number $V = 45_{10} = 2D_{16}$:
    
    $$
    \begin{array}{ll}
    \text{1. Vector Number in Decimal:} & V = 45 \\
    \text{2. Entry Size in Bytes:} & S_{\text{entry}} = 4 \text{ bytes} \\
    \text{3. Memory Offset Calculation:} & \text{Offset} = 45 \times 4 = 180_{10} = 00B4_{16} \\
    \text{4. Memory Address of Offset ($IP$):} & \text{0x000B4} \text{ and } \text{0x000B5} \\
    \text{5. Memory Address of Segment ($CS$):} & \text{0x000B6} \text{ and } \text{0x000B7}
    \end{array}
    $$
    
    The CPU loads $IP \leftarrow \text{Memory}[000B4\text{H}]$ and $CS \leftarrow \text{Memory}[000B6\text{H}]$ to begin executing the ISR.

---

### 5.3 Microarchitectural Interrupt Execution Sequence

When an external device asserts the interrupt request line, the processor transitions through a rigorous multi-step hardware and software execution sequence:

<div style="width: 100%; overflow-x: auto; white-space: nowrap; padding-bottom: 8px;">
$\text{1. Sample INTR at Inst End} \longrightarrow \text{2. Reset IE Flip-Flop} \longrightarrow \text{3. Push PSW to Stack} \longrightarrow \text{4. Push PC to Stack} \longrightarrow \text{5. Assert INTA \& Read Vector} \longrightarrow \text{6. Load PC from IVT} \longrightarrow \text{7. Execute ISR} \longrightarrow \text{8. Execute IRET}$
</div>

1. **Atomic Instruction Completion**: The CPU does **not** abort the currently executing instruction. It allows the current instruction to complete all its pipeline stages (Instruction Fetch $\to$ Decode $\to$ Execute $\to$ Memory $\to$ Writeback). The interrupt line is sampled during the final clock cycle of the instruction execution phase.
2. **Interrupt Masking**: The CPU automatically clears the Interrupt Enable flip-flop ($IE \leftarrow 0$) to disable any subsequent maskable interrupts from corrupting state during the transition.
3. **State Preservation (Hardware Push)**:
   - The Program Status Word / Flags register ($PSW$) is pushed onto the system stack:

$$ SP \leftarrow SP - 2; \quad M[SP] \leftarrow PSW $$

   - The Program Counter ($PC$), pointing to the return instruction $i+1$, is pushed onto the stack:

$$ SP \leftarrow SP - 2; \quad M[SP] \leftarrow PC $$

4. **Vector Acquisition ($\overline{\text{INTA}}$ Cycle)**: The CPU issues an active-low Interrupt Acknowledge pulse ($\overline{\text{INTA}}$) on the control bus. In response, the interrupting interface places its vector number $V$ onto the data bus.
5. **Branch to ISR**: The CPU reads vector $V$, computes the IVT address, fetches the starting address of the ISR, and loads it into $PC$.
6. **Context Preservation (Software Push)**: The first instructions of the ISR push all CPU general-purpose registers that the ISR will overwrite onto the stack.
7. **Device Service Execution**: The ISR communicates with the device interface, transfers data bytes, clears the device's interrupt request flag, and optionally sends an End-of-Interrupt (EOI) command.
8. **Context Restoration (Software Pop)**: The ISR restores all saved general-purpose registers in reverse order.
9. **Return from Interrupt (`IRET`)**: The CPU executes the `IRET` instruction, which pops the saved $PC$ and $PSW$ off the stack and re-enables interrupts by restoring the previous $IE$ state:

$$ PC \leftarrow M[SP]; \quad SP \leftarrow SP + 2 $$

$$ PSW \leftarrow M[SP]; \quad SP \leftarrow SP + 2 $$

---

### 5.4 Interrupt Latency and Overhead Formulations

**Interrupt Latency** is the exact time delay between the assertion of an interrupt request by an external peripheral and the execution of the first useful instruction in the Interrupt Service Routine.

```mermaid
flowchart TD
    direction TB
    subgraph LatencyBreakdown["Total Interrupt Latency Breakdown"]
        direction TB
        T1["$T_{\text{curr\_inst}}$: Time to complete current instruction (0 to $T_{\max}$)"]
        T2["$T_{\text{stack\_save}}$: Memory cycles to push $PC$ and $PSW$ to Stack"]
        T3["$T_{\text{inta\_handshake}}$: Bus cycles for $\overline{\text{INTA}}$ pulse and vector fetch"]
        T4["$T_{\text{ivt\_read}}$: Memory access cycles to read ISR address from IVT"]
        T5["$T_{\text{context\_save}}$: Software execution cycles to push general registers"]
    end
    T1 --> T2 --> T3 --> T4 --> T5
```

The mathematical formulation for total interrupt latency is:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{T_{\text{latency}} = T_{\text{curr\_inst}} + T_{\text{stack\_save}} + T_{\text{inta\_handshake}} + T_{\text{ivt\_read}} + T_{\text{context\_save}}} $$
</div>

- **Worst-case Latency**: Occurs when the interrupt arrives just as the CPU begins executing its slowest unpipelined instruction (e.g., multi-cycle division or memory-string copy, where $T_{\text{curr\_inst}} = T_{\text{inst\_max}}$).
- **Best-case Latency**: Occurs when the interrupt arrives during the final clock cycle of a single-cycle instruction ($T_{\text{curr\_inst}} \approx 0$).

---

## 6. Priority Resolution & Hardware Arbitration

When multiple peripheral devices assert interrupt requests simultaneously, the processor requires a deterministic arbitration mechanism to establish service order. Priority resolution schemes are implemented either in **serial hardware (Daisy Chaining)** or **parallel hardware (Priority Controllers)**.

---

### 6.1 Serial Hardware Arbitration: Daisy Chaining

In a **Daisy Chain** priority arrangement, all peripheral devices share a single common open-collector Interrupt Request line ($\overline{\text{INTR}}$), but the Interrupt Acknowledge signal ($\overline{\text{INTA}}$) is chained serially from device to device.

```mermaid
flowchart TD
    direction TB
    CPU["<b>Central Processor (CPU)</b><br/>INTR Input (Wired-OR)<br/>INTA Output (Daisy Chain Driver)"]

    subgraph DaisyChainBus["Serial Daisy-Chain Priority Cascade"]
        direction TB
        DEV1["<b>Device 1 (Highest Priority)</b><br/>PI: High (Vcc)<br/>PO: Connects to Dev 2 PI"]
        DEV2["<b>Device 2 (Second Priority)</b><br/>PI: Driven by Dev 1 PO<br/>PO: Connects to Dev 3 PI"]
        DEV3["<b>Device 3 (Lowest Priority)</b><br/>PI: Driven by Dev 2 PO<br/>PO: Unconnected / Terminator"]
    end

    DEV1 & DEV2 & DEV3 -->|"Shared Common Line (Wired-OR)"| CPU
    CPU -->|"INTA Signal"| DEV1
    DEV1 -->|"Passes INTA if no request"| DEV2
    DEV2 -->|"Passes INTA if no request"| DEV3
```

#### Circuit Architecture & Operational Logic
Each interface in the daisy chain possesses a Priority-In ($PI$) input pin and a Priority-Out ($PO$) output pin:

```mermaid
flowchart TD
    direction TB
    subgraph DeviceLogic["Internal Logic of Device $k$ Interface"]
        direction TB
        PI["Priority In ($PI$)"]
        REQ["Internal Request Flip-Flop ($R_k$)"]
        VEC_GEN["Vector Address Generator<br/>(Places vector on Data Bus)"]
        PO["Priority Out ($PO$)"]
        
        PI -->|"PI = 1"| AND1["AND Gate"]
        REQ -->|"Request = 1"| AND1
        AND1 -->|"Asserts"| VEC_GEN
        
        REQ -->|"Request = 1"| INV["Inverter"]
        INV --> AND2["AND Gate"]
        PI --> AND2
        AND2 -->|"Drives"| PO
    end
```

The logic equations governing each interface stage $k$ are:

$$ \text{Vector Enable}_k = PI_k \cdot R_k $$

$$ PO_k = PI_k \cdot \overline{R_k} $$

- **Highest Priority Device ($D_1$)**: Has its $PI$ permanently tied to high logic level ($V_{cc} = 1$).
- **If Device 1 requested an interrupt ($R_1 = 1$)**: When the CPU asserts $\text{INTA}$ ($PI_1 = 1$), Device 1 sets $PO_1 = 0$, completely blocking the $\text{INTA}$ signal from propagating downstream. Device 1 enables its vector generator and places its vector onto the data bus.
- **If Device 1 did not request an interrupt ($R_1 = 0$)**: It propagates the grant downstream by setting $PO_1 = 1 \cdot \overline{0} = 1$, passing the acknowledge token to Device 2.
- **Priority Hierarchy**: Strictly established by physical physical proximity to the CPU along the acknowledge line:

$$ \text{Priority}(D_1) > \text{Priority}(D_2) > \text{Priority}(D_3) > \dots > \text{Priority}(D_N) $$

#### Propagation Delay Analysis & Clock Frequency Constraints
Each interface stage introduces a finite combinational propagation delay $\tau_d$ through its internal gating logic.

For a chain of $N$ devices, if the lowest-priority device ($D_N$) requests service:

$$ \boxed{T_{\text{propagation\_max}} = (N - 1) \cdot \tau_d} $$

To ensure that the acknowledge signal reliably settles before the CPU samples the data bus for the vector, the $\text{INTA}$ pulse width $T_{\text{ack}}$ must satisfy:

$$ T_{\text{ack}} \ge (N - 1) \cdot \tau_d + T_{\text{setup}} $$

where $T_{\text{setup}}$ is the setup time required by the processor data bus buffers.

!!! danger "⚠️ Daisy Chain Scalability Limits"
    Because propagation delay scales linearly with device count ($\mathcal{O}(N)$), daisy chaining cannot support arbitrarily large numbers of devices. Long chains violate bus timing constraints and cause **starvation** of low-priority devices if higher-priority peripherals make frequent requests.

---

### 6.2 Parallel Hardware Arbitration: Priority Interrupt Controllers

To overcome the linear propagation latency of daisy chains, high-performance systems employ **Parallel Priority Interrupt Controllers** (e.g., the classic Intel 8259A PIC or ARM Generic Interrupt Controller - GIC).

```mermaid
flowchart TD
    direction TB
    subgraph PIC_8259["Parallel Priority Interrupt Controller (8259A)"]
        direction TB
        IRR["<b>Interrupt Request Register (IRR)</b><br/>Latches asynchronous inputs $IR_0 \dots IR_7$"]
        IMR["<b>Interrupt Mask Register (IMR)</b><br/>Software masks unwanted channels"]
        PR_LOGIC["<b>Priority Resolver Logic</b><br/>8-to-3 Priority Encoder ($O(1)$ parallel logic)"]
        ISR_REG["<b>In-Service Register (ISR)</b><br/>Tracks currently executing interrupt"]
        
        IRR --> PR_LOGIC
        IMR --> PR_LOGIC
        PR_LOGIC --> ISR_REG
        PR_LOGIC --> INT_OUT["Drives CPU INTR Pin"]
    end

    CPU["CPU"] <--> INT_OUT
```

#### Internal Architecture
1. **Interrupt Request Register (IRR)**: An 8-bit register that stores bits indicating which interrupt request lines ($IR_0 \dots IR_7$) have active pending requests.
2. **Interrupt Mask Register (IMR)**: An 8-bit register programmable by the CPU. Writing a $1$ into bit $i$ masks (disables) request line $IR_i$ without affecting other lines.
3. **Priority Resolver Logic (Priority Encoder)**: A fast, parallel combinational circuit that evaluates all unmasked pending requests simultaneously in $\mathcal{O}(1)$ time and selects the highest-priority active channel.
4. **In-Service Register (ISR)**: An 8-bit register storing the channel number currently being serviced by the CPU. It prevents lower-priority interrupts from pre-empting the current routine while allowing higher-priority interrupts to nest cleanly.

#### Priority Modes
- **Fixed Priority (Fully Nested Mode)**: Channel $IR_0$ has the highest absolute priority, descending monotonically to $IR_7$ (lowest).
- **Rotating Priority (Round-Robin Mode)**: To guarantee fairness and eliminate starvation, the device that was just serviced is automatically assigned the lowest priority, and the next sequential channel becomes highest priority.

---

## 7. Direct Memory Access (DMA)

While Interrupt-Driven I/O frees the CPU from polling, **data transfer still routes through the CPU**. Transferring a block of $N$ words requires executing an entire software loop inside the ISR:

```assembly
; Typical Interrupt-Driven Transfer Loop Inside ISR
TRANSFER_LOOP:
    IN   AL, DATA_PORT    ; Cycle 1: Read from I/O port into CPU accumulator
    MOV  [EDI], AL        ; Cycle 2: Write from CPU accumulator into RAM
    INC  EDI              ; Cycle 3: Increment buffer memory address
    DEC  ECX              ; Cycle 4: Decrement byte counter
    JNZ  TRANSFER_LOOP    ; Cycle 5: Conditional branch
```

Every single byte transfer consumes multiple memory cycles and CPU instruction executions. For high-speed peripherals (NVMe SSDs streaming at $7\text{ GB/s}$, 100-Gbps Ethernet cards streaming at $12.5\text{ GB/s}$), the CPU cannot execute the ISR loop fast enough. The CPU saturates completely, and peripheral buffers overrun.

**Direct Memory Access (DMA)** eliminates this bottleneck by equipping the system with a dedicated hardware co-processor: the **DMA Controller (DMAC)**. The DMAC takes over mastership of the system address, data, and control buses to stream data **directly between the peripheral and main memory with zero CPU intervention**.

```mermaid
flowchart TD
    direction TB
    subgraph DMAC_System["DMA Controller Hardware Interfacing"]
        direction TB
        DEV["High-Speed I/O Peripheral<br/>(Disk Controller / NIC)"]
        DMAC["<b>DMA Controller (DMAC)</b><br/>Bus Master Hardware"]
        CPU["<b>Host CPU</b><br/>Releases Bus upon HOLD"]
        MEM["<b>Main Memory (RAM)</b><br/>Direct Source / Destination"]
    end

    DEV -->|"1. DREQ (DMA Request)"| DMAC
    DMAC -->|"2. HOLD (Bus Request - BR)"| CPU
    CPU -->|"3. HLDA (Bus Grant - BG)"| DMAC
    DMAC -->|"4. DACK (DMA Acknowledge)"| DEV
    DMAC -->|"5. Memory Address Bus ($A_{31} \dots A_0$)"| MEM
    DEV <-->|"6. Direct System Data Bus ($D_{31} \dots D_0$)"| MEM
    DMAC -->|"7. Control Signals ($\overline{\text{MEMR}} / \overline{\text{MEMW}}$)"| MEM
    DMAC -->|"8. TC Interrupt (Terminal Count)"| CPU
```

---

### 7.1 Internal Architecture of a DMA Controller

A DMA Controller contains dedicated registers for each DMA channel:

```mermaid
flowchart TD
    subgraph DMAC_Registers["DMAC Internal Channel Registers"]
        direction TB
        MAR["<b>Memory Address Register (MAR)</b><br/>Holds target 32/64-bit RAM address<br/>Auto-incremented after each transfer"]
        WCR["<b>Word Count Register (WCR)</b><br/>Holds number of words to transfer<br/>Auto-decremented after each transfer"]
        CR["<b>Control Register</b><br/>Specifies transfer direction (Read/Write),<br/>Operating mode (Burst/Cycle Stealing)"]
        SR["<b>Status Register</b><br/>Holds channel state, Active flags,<br/>and Terminal Count (TC) status"]
    end
```

- **Memory Address Register (MAR)**: Initialized by the CPU with the base memory buffer address. After every word transferred, the DMAC automatically increments (or decrements) this register to point to the next consecutive memory cell.
- **Word Count Register (WCR)**: Initialized by the CPU with the total number of words to be transferred. After every word transferred, the DMAC automatically decrements this register. When the count reaches zero, the DMAC asserts the **Terminal Count ($TC$)** signal to terminate the transfer and generate an interrupt to the CPU.
- **Control Register**: Programmed by the CPU to define the transfer direction ($\text{I/O} \to \text{Memory}$ or $\text{Memory} \to \text{I/O}$), transfer mode (Burst vs Cycle Stealing), and data width (8-bit, 16-bit, 32-bit, 64-bit).
- **Status Register**: Reflects whether a channel is active, whether $TC$ has been reached, and records any bus error conditions.

---

### 7.2 The DMA Bus Arbitration Handshake Protocol

The handshaking protocol governing a complete DMA transfer sequence operates in five distinct phases:

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{lll}
\hline
\textbf{Phase} & \textbf{Participating Hardware} & \textbf{Operational Handshake Step} \\
\hline
\text{1. CPU Initialization} & \text{CPU} \longrightarrow \text{DMAC} & \text{CPU programs DMAC: writes buffer address to MAR, block size to WCR, and mode to CR.} \\
\text{2. Device Request} & \text{Peripheral} \longrightarrow \text{DMAC} & \text{Peripheral asserts DMA Request ($\text{DREQ}$) line when its buffer has data ready.} \\
\text{3. Bus Arbitration} & \text{DMAC} \longleftrightarrow \text{CPU} & \text{DMAC asserts Bus Request ($\text{HOLD} / \text{BR}$) line to CPU.} \\
& & \text{CPU completes current bus cycle, floats its address/data/control lines into high-impedance ($Z$) state,} \\
& & \text{and asserts Bus Grant ($\text{HLDA} / \text{BG}$) line to DMAC.} \\
\text{4. Direct Transfer} & \text{DMAC} \longleftrightarrow \text{Device} \longleftrightarrow \text{RAM} & \text{DMAC asserts DMA Acknowledge ($\text{DACK}$) to peripheral.} \\
& & \text{DMAC places address on Address Bus, activates memory and I/O control lines.} \\
& & \text{Data word streams directly between peripheral and memory across Data Bus.} \\
& & \text{DMAC increments MAR and decrements WCR.} \\
\text{5. Termination} & \text{DMAC} \longrightarrow \text{CPU} & \text{When $\text{WCR} = 0$, DMAC deasserts $\text{HOLD}$, releases bus back to CPU, and asserts $TC$ interrupt.} \\
\hline
\end{array}
$$
</div>

---

### 7.3 DMA Operating Modes: Burst vs Cycle Stealing vs Transparent

The manner in which the DMA controller utilizes the system bus defines three distinct operating modes:

```mermaid
flowchart TD
    subgraph DMAModes["Comparison of DMA Operating Modes"]
        direction TB
        BURST["<b>Burst Mode (Block Transfer)</b><br/>DMAC seizes bus for entire block<br/>Highest throughput / CPU 100% blocked"]
        STEAL["<b>Cycle Stealing Mode</b><br/>DMAC steals 1 cycle per word<br/>Interleaves CPU & DMA / No CPU starvation"]
        TRANS["<b>Transparent (Hidden) Mode</b><br/>DMAC transfers only during ALU cycles<br/>Zero CPU slowdown / Complex hardware"]
    end
```

#### 1. Burst Mode (Block Transfer Mode)
- **Mechanism**: The DMAC asserts $\text{HOLD}$, acquires bus mastership, and transfers the **entire contiguous block of data** (all $N$ words) without releasing the system bus. Only after the entire block is transferred and $\text{WCR} = 0$ does the DMAC deassert $\text{HOLD}$ and return the bus to the CPU.
- **Advantages**: Maximum possible data transfer bandwidth. Eliminates repeated bus acquisition and release handshake overheads.
- **Disadvantages**: The CPU is completely locked out of main memory for the entire transfer duration. The CPU stalls as soon as its on-chip cache encounters a miss or needs to perform an external bus cycle. Unacceptable in hard real-time systems.

#### 2. Cycle Stealing Mode (Single-Byte Transfer Mode)
- **Mechanism**: The DMAC requests the bus, acquires mastership, transfers **exactly one word (or byte)**, and immediately releases the bus back to the CPU. It repeats this request-transfer-release handshake cycle for every subsequent word until the entire block is transferred.
- **Advantages**: Prevents CPU starvation. The CPU and DMA controller interleave access to the system memory bus. High-priority CPU operations continue with minimal delay.
- **Disadvantages**: Substantially higher arbitration overhead because the $\text{HOLD}/\text{HLDA}$ handshake protocol is executed repeatedly for every single word.

#### 3. Transparent Mode (Hidden DMA / Interleaved DMA)
- **Mechanism**: The DMAC monitors the CPU's internal clock and execution phase. It transfers data over the system bus **strictly during clock cycles when the CPU is executing internal operations** (such as instruction decoding or multi-cycle ALU arithmetic) that do not require access to the external system bus.
- **Advantages**: **Zero CPU slowdown**. The data transfer occurs with 0% CPU block time.
- **Disadvantages**: Requires sophisticated, expensive bus-snooping and timing-detection hardware. If the CPU is executing a memory-intensive loop, DMA throughput drops to near zero.

---

## 8. Quantitative DMA Formulations & Mathematical Derivations

The mathematical analysis of DMA performance, memory bandwidth consumption, and CPU degradation is one of the most frequently tested topics in the GATE Computer Science examination.

### 8.1 CPU Block Time in Cycle Stealing Mode

Consider a peripheral transferring data to memory via DMA in cycle stealing mode:

Let:
- $r$: Data production rate of the peripheral device ($\text{bytes/second}$).
- $B$: System memory bus bandwidth ($\text{bytes/second}$).
- $T_{\text{bus}} = \tau_{\text{mem}}$: Time required to transfer one data unit (word/byte) over the memory bus ($\text{seconds}$).
- $T_{\text{dev}}$: Time taken by the peripheral to prepare or accumulate one data unit ($\text{seconds}$).

Since the peripheral prepares one data unit every $T_{\text{dev}}$ seconds:

$$ T_{\text{dev}} = \frac{1}{r} $$

When that data unit is ready, the DMAC steals one memory bus cycle of duration $T_{\text{bus}}$ to write it to RAM:

$$ T_{\text{bus}} = \frac{1}{B} $$

During every interval of length $T_{\text{dev}}$, the CPU is blocked from using the memory bus for exactly $T_{\text{bus}}$ seconds.

Therefore, the fraction of time the CPU is blocked by DMA cycle stealing is:

$$ \text{Fraction of CPU Blocked} = \frac{T_{\text{bus}}}{T_{\text{dev}}} = \frac{1/B}{1/r} = \frac{r}{B} $$

Expressed as an exact percentage:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\% \text{ CPU Time Blocked} = \frac{T_{\text{bus}}}{T_{\text{dev}}} \times 100\% = \frac{r}{B} \times 100\%} $$
</div>

And the remaining processing capacity available to the CPU is:

$$ \boxed{\% \text{ CPU Processing Capacity Available} = \left( 1 - \frac{r}{B} \right) \times 100\%} $$

---

### 8.2 Memory Cycle Stealing Ratio Formulation

In many GATE problems, timing is given in terms of CPU clock frequency $f_{\text{cpu}}$ and clock cycle counts rather than transfer rates.

Let:
- $f_{\text{cpu}}$: CPU clock frequency ($\text{Hz}$), with clock period $t_{\text{clk}} = \frac{1}{f_{\text{cpu}}}$.
- $C_{\text{mem}}$: Number of clock cycles required for one memory bus cycle ($T_{\text{bus}} = C_{\text{mem}} \times t_{\text{clk}}$).
- $W$: Word width of the DMA transfer ($\text{bytes}$).
- $r$: Peripheral data rate ($\text{bytes/second}$).

The number of words transferred per second is:

$$ N_{\text{words/sec}} = \frac{r}{W} $$

Each word steals $C_{\text{mem}}$ clock cycles. Hence, the total clock cycles stolen from the CPU per second is:

$$ \text{Cycles Stolen per Second} = N_{\text{words/sec}} \times C_{\text{mem}} = \frac{r}{W} \times C_{\text{mem}} $$

Since the CPU generates $f_{\text{cpu}}$ total clock cycles per second:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\% \text{ CPU Time Blocked} = \frac{\text{Cycles Stolen per Second}}{f_{\text{cpu}}} \times 100\% = \frac{r \times C_{\text{mem}}}{W \times f_{\text{cpu}}} \times 100\%} $$
</div>

---

### 8.3 Multi-Channel DMA Bandwidth Summation & Bus Saturation

When multiple peripheral devices ($D_1, D_2, \dots, D_k$) transfer data simultaneously through independent channels of a DMA controller:

The aggregate fraction of CPU time blocked is the direct linear summation of their individual bandwidth demands:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\% \text{ Total CPU Block Time} = \sum_{i=1}^{k} \frac{r_i}{B} \times 100\%} $$
</div>

- **Bus Saturation Condition**: If $\sum_{i=1}^k r_i = B$, the memory bus is $100\%$ saturated. The CPU is completely halted, and DMA operates at maximum capacity.
- **Overrun / Data Loss Condition**: If $\sum_{i=1}^k r_i > B$, the peripheral data arrival rate exceeds the memory bus bandwidth. Peripheral buffers will inevitably experience **overrun errors** and lose data.

---

### 8.4 Burst Mode Total Transfer Time

In Burst Mode, transferring a block of size $S_{\text{block}}$ bytes requires:

$$ T_{\text{burst}} = T_{\text{bus\_acquire}} + \left( \frac{S_{\text{block}}}{B} \right) + T_{\text{bus\_release}} $$

where $T_{\text{bus\_acquire}}$ and $T_{\text{bus\_release}}$ represent the initial and final $\text{HOLD}/\text{HLDA}$ handshaking latencies.

---

## 9. Comprehensive Step-by-Step Worked GATE PYQs

---

### 9.1 GATE 2024 / Recent: DMA Cycle Stealing with Clock Frequency & Bus Width

???+ example "GATE CS Numerical Archetype 1: DMA Overhead Calculation"
    **Problem Statement**:  
    A system has a $64\text{-bit}$ wide system bus running at a clock frequency of $100\text{ MHz}$. A memory read or write cycle requires $4$ bus clock cycles. A high-speed network interface card (NIC) continuously streams data at a rate of $128\text{ MB/s}$ ($1\text{ MB} = 10^6\text{ bytes}$) and transfers data to main memory in **cycle stealing DMA mode**.
    
    1. Calculate the percentage of time the CPU is blocked due to DMA transfers.
    2. If the CPU was executing a compute-bound benchmark program that requires $50\text{ seconds}$ when no DMA is active, calculate the new execution time of the program in the presence of this DMA transfer.

    **Step-by-Step Mathematical Derivation**:

    **Step 1: Determine the memory bus bandwidth ($B$)**
    - System bus width: $W = 64\text{ bits} = 8\text{ bytes}$.
    - Bus clock frequency: $f = 100\text{ MHz} \implies t_{\text{clk}} = \frac{1}{100 \times 10^6\text{ s}^{-1}} = 10\text{ ns}$.
    - Bus cycles per memory transfer: $C_{\text{mem}} = 4\text{ cycles}$.
    - Time required to transfer one $8\text{-byte}$ word:

    $$ T_{\text{bus}} = 4 \times 10\text{ ns} = 40\text{ ns} = 40 \times 10^{-9}\text{ s} $$

    - Maximum memory bus transfer bandwidth:

    $$ B = \frac{W}{T_{\text{bus}}} = \frac{8\text{ bytes}}{40 \times 10^{-9}\text{ s}} = 200 \times 10^6\text{ B/s} = 200\text{ MB/s} $$

    **Step 2: Calculate CPU Block Percentage**
    - Peripheral streaming rate: $r = 128\text{ MB/s} = 128 \times 10^6\text{ B/s}$.
    - Applying the authoritative ratio formula:

    $$ \% \text{ CPU Time Blocked} = \frac{r}{B} \times 100\% = \frac{128 \times 10^6}{200 \times 10^6} \times 100\% = \frac{128}{200} \times 100\% = \mathbf{64.0\%} $$

    **Step 3: Alternative Verification via Cycles Stolen per Second**
    - Total clock cycles generated by the bus per second:

    $$ f_{\text{total}} = 100 \times 10^6\text{ cycles/sec} $$

    - Number of 8-byte words transferred per second:

    $$ N_{\text{words}} = \frac{128 \times 10^6\text{ B/s}}{8\text{ B/word}} = 16 \times 10^6\text{ words/sec} $$

    - Bus clock cycles consumed by DMA per second:

    $$ \text{Cycles}_{\text{DMA}} = 16 \times 10^6 \times 4\text{ cycles} = 64 \times 10^6\text{ cycles/sec} $$

    - Percentage of bus cycles stolen:

    $$ \% \text{ Blocked} = \frac{64 \times 10^6}{100 \times 10^6} \times 100\% = \mathbf{64.0\%} \quad (\mathbf{Verified!}) $$

    **Step 4: Calculate the Degraded Program Execution Time**
    - The CPU executes its compute-bound benchmark program only during the remaining fraction of time when the bus is not stolen:

    $$ \text{Fraction Available} = 1 - 0.64 = 0.36 = 36.0\% $$

    - Let $T_{\text{new}}$ be the total elapsed time required to complete 50 seconds worth of CPU work:

    $$ T_{\text{new}} \times (1 - 0.64) = 50\text{ s} $$

    $$ T_{\text{new}} = \frac{50}{0.36} = \frac{5000}{36} \approx \mathbf{138.89\text{ seconds}} $$

---

### 9.2 Classic GATE PYQ: Memory Cycle Stealing with Preparation Latency

???+ example "GATE CS Numerical Archetype 2: Preparation Time vs Memory Cycle Time"
    **Problem Statement**:  
    An I/O device transfers data to main memory using DMA in cycle stealing mode. The device produces one $16\text{-bit}$ word every $5\,\mu\text{s}$. The CPU operates with a memory cycle time of $250\text{ ns}$. Find the percentage by which CPU execution is slowed down due to this I/O activity.

    **Step-by-Step Mathematical Derivation**:

    $$
    \begin{array}{ll}
    \text{1. Word Preparation Time by Device ($T_{\text{dev}}$):} & 5\,\mu\text{s} = 5000\text{ ns} \\
    \text{2. Memory Bus Cycle Time ($T_{\text{bus}}$):} & 250\text{ ns} \\
    \text{3. Cycle Stealing Mechanism:} & \text{Device steals 1 memory cycle of } 250\text{ ns every } 5000\text{ ns.} \\
    \text{4. CPU Block Time Percentage:} & \text{Block \%} = \frac{T_{\text{bus}}}{T_{\text{dev}}} \times 100\% = \frac{250\text{ ns}}{5000\text{ ns}} \times 100\% \\
    \text{5. Evaluation:} & \text{Block \%} = \frac{1}{20} \times 100\% = \mathbf{5.0\%}
    \end{array}
    $$

    The CPU is slowed down by exactly $\mathbf{5\%}$, retaining $95\%$ of its processing bandwidth.

---

### 9.3 GATE PYQ: Daisy Chain Interrupt Propagation Latency

???+ example "GATE CS Numerical Archetype 3: Daisy Chain Timing & Max Devices"
    **Problem Statement**:  
    In a daisy-chained interrupt priority system, $8$ devices are connected to a processor. Each device interface logic introduces a propagation delay of $15\text{ ns}$ from its $PI$ input to its $PO$ output. Once the acknowledge signal reaches the requesting interface, an internal logic delay of $20\text{ ns}$ is required to place the interrupt vector on the system data bus. The CPU data bus requires a setup time of $10\text{ ns}$ before the falling edge of the acknowledge signal.
    
    1. Calculate the minimum duration (pulse width) of the $\overline{\text{INTA}}$ signal required to ensure reliable operation when the lowest-priority device requests service.
    2. If the system specifies that the maximum allowable $\overline{\text{INTA}}$ pulse width is $200\text{ ns}$, find the maximum number of devices that can be safely daisy-chained.

    **Step-by-Step Mathematical Derivation**:

    **Step 1: Minimum Pulse Width for 8 Devices**
    - Number of devices: $N = 8$.
    - The lowest-priority device is Device 8. The $\overline{\text{INTA}}$ signal must propagate through the first $(N - 1) = 7$ devices before reaching Device 8:

    $$ T_{\text{prop}} = (N - 1) \times \tau_d = (8 - 1) \times 15\text{ ns} = 7 \times 15 = 105\text{ ns} $$

    - At Device 8, vector generation delay: $T_{\text{gen}} = 20\text{ ns}$.
    - Setup time at CPU data bus: $T_{\text{setup}} = 10\text{ ns}$.
    - Total minimum $\overline{\text{INTA}}$ pulse width:

    $$ T_{\text{ack\_min}} = T_{\text{prop}} + T_{\text{gen}} + T_{\text{setup}} = 105 + 20 + 10 = \mathbf{135\text{ ns}} $$

    **Step 2: Maximum Safe Device Count for $T_{\text{ack\_max}} = 200\text{ ns}$**
    - The timing constraint is:

    $$ (N - 1) \times 15\text{ ns} + 20\text{ ns} + 10\text{ ns} \le 200\text{ ns} $$

    $$ (N - 1) \times 15 \le 200 - 30 = 170 $$

    $$ N - 1 \le \frac{170}{15} \approx 11.33 $$

    $$ N - 1 \le 11 \implies N \le 12 $$

    - Maximum number of devices that can be supported without timing violations is $\mathbf{12\text{ devices}}$.

---

### 9.4 GATE PYQ: Memory-Mapped I/O Address Space Cannibalization

???+ example "GATE CS Numerical Archetype 4: Address Range & Decoding"
    **Problem Statement**:  
    A processor has a $24\text{-bit}$ physical address bus and an $8\text{-bit}$ data bus. The system uses **Memory-Mapped I/O**.
    - Main memory is allocated starting at address `0x000000`.
    - I/O devices are assigned addresses in the high memory region where the upper four address lines $A_{23} A_{22} A_{21} A_{20} = 1111_2$.
    - Within this I/O region, a 3-to-8 decoder driven by address lines $A_{19} A_{18} A_{17}$ generates chip-select signals for up to 8 peripheral controllers.
    
    Calculate:
    1. The total physical address space of the processor.
    2. The maximum capacity of physical RAM that can be installed.
    3. The size of the reserved I/O address space.

    **Step-by-Step Mathematical Derivation**:

    $$
    \begin{array}{ll}
    \text{1. Total Address Space:} & 2^{24}\text{ bytes} = 16\text{ MB} = 16,777,216\text{ bytes} \\
    \text{2. Condition for I/O Range:} & A_{23} A_{22} A_{21} A_{20} = 1111_2 = \text{F}_{16} \\
    \text{3. Remaining Unconstrained Bits in I/O:} & A_{19} \dots A_0 = 20\text{ address lines} \\
    \text{4. Size of Reserved I/O Space:} & 2^{20}\text{ bytes} = \mathbf{1\text{ MB}} \quad (\text{Address range: 0xF00000 to 0xFFFFFF}) \\
    \text{5. Available Main Memory (RAM) Space:} & 16\text{ MB} - 1\text{ MB} = \mathbf{15\text{ MB}} \quad (\text{Address range: 0x000000 to 0xEFFFFF})
    \end{array}
    $$

---

## 10. Pen-and-Paper Mental Shortcuts & Traps

!!! tip "💡 Mental Shortcut: The DMA Ratio Rule"
    To calculate CPU blocking percentage on scratch paper in 5 seconds:
    
    $$ \text{Block \%} = \frac{\text{Slow Peripheral Transfer Rate}}{\text{Fast System Bus Bandwidth}} \times 100\% $$
    
    **Unit Check**: Always convert both rates into identical units (e.g., bytes/second or MB/s) before performing division!

!!! warning "⚠️ Common Trap: Inverting the DMA Numerator and Denominator"
    A frequent mistake in GATE is calculating $\frac{T_{\text{dev}}}{T_{\text{bus}}}$ instead of $\frac{T_{\text{bus}}}{T_{\text{dev}}}$.
    - $T_{\text{bus}}$ is the small duration (e.g., $100\text{ ns}$) the bus is busy writing.
    - $T_{\text{dev}}$ is the large interval (e.g., $10\,\mu\text{s}$) between bytes.
    The ratio must always evaluate to $\le 1.0$ (or $\le 100\%$). If your answer is $> 100\%$, you have inverted the fraction or the peripheral is overflowing the bus!

!!! warning "⚠️ Common Trap: Interrupt Latency vs ISR Execution Time"
    Never conflate **Interrupt Latency** with **Total Interrupt Service Time**:
    - **Interrupt Latency**: Time to *reach* the first instruction of the ISR ($T_{\text{curr\_inst}} + T_{\text{save\_pc\_psw}} + T_{\text{vector\_fetch}}$).
    - **Total Service Time**: Interrupt Latency $+$ ISR execution body $+$ register restore $+$ `IRET`.

!!! danger "⚠️ Common Trap: Bus Width in Data Rate Conversion"
    If a question states "Bus transfers 4 bytes in 200 ns", the memory bus bandwidth is:
    
    $$ B = \frac{4\text{ Bytes}}{200\text{ ns}} = 20\text{ MB/s} $$
    
    Do NOT assume the bus transfers only 1 byte per cycle unless the bus width is explicitly specified as 8-bit!

---

## 11. Summary & Formula Reference Sheet

| Parameter / Metric | Symbol / Variable | Authoritative Formula |
| :--- | :---: | :--- |
| **Usable RAM in MMIO** | $M_{\text{usable}}$ | $M_{\text{usable}} = 2^n - N_{\text{IO\_Addresses}}$ |
| **Foldback Shadow Addresses** | $N_{\text{shadow}}$ | $N_{\text{shadow}} = 2^u \quad (u = \text{unconnected address lines})$ |
| **IVT Entry Memory Address** | $\text{Addr}_{\text{IVT}}$ | $\text{Addr}_{\text{IVT}} = \text{Base} + (V \times S_{\text{entry}})$ |
| **Daisy Chain Max Propagation** | $T_{\text{prop\_max}}$ | $T_{\text{prop\_max}} = (N - 1) \cdot \tau_d$ |
| **Daisy Chain Min Acknowledge Pulse** | $T_{\text{ack\_min}}$ | $T_{\text{ack\_min}} = (N - 1) \cdot \tau_d + T_{\text{gen}} + T_{\text{setup}}$ |
| **DMA CPU Block \% (Rate formulation)** | $\% \text{ Blocked}$ | $\% \text{ Blocked} = \frac{r}{B} \times 100\% = \frac{T_{\text{bus}}}{T_{\text{dev}}} \times 100\%$ |
| **DMA CPU Block \% (Cycle formulation)** | $\% \text{ Blocked}$ | $\% \text{ Blocked} = \frac{r \times C_{\text{mem}}}{W \times f_{\text{cpu}}} \times 100\%$ |
| **CPU Available Capacity under DMA** | $\% \text{ Avail}$ | $\% \text{ Avail} = \left(1 - \frac{r}{B}\right) \times 100\%$ |
| **Multi-Channel DMA Total Block \%** | $\% \text{ Total}$ | $\% \text{ Total} = \sum_{i=1}^k \frac{r_i}{B} \times 100\%$ |
| **Burst Mode Transfer Duration** | $T_{\text{burst}}$ | $T_{\text{burst}} = T_{\text{acquire}} + \frac{S_{\text{block}}}{B} + T_{\text{release}}$ |
