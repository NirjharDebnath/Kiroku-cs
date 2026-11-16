# 06. Instruction Pipelining & Hazards

The central objective of processor microarchitecture is to maximize instruction throughput while managing silicon area, power dissipation, and clock cycle latency. In a non-pipelined processor, an instruction must traverse the complete execution cycle—instruction fetch, operand decoding, arithmetic evaluation, memory access, and register write-back—before the succeeding instruction can begin. Consequently, the vast majority of functional hardware units sit idle during any given clock period.

**Instruction Pipelining** is an implementation technique wherein multiple instructions are overlapped in execution. Pipelining transforms the processor into an assembly line of specialized hardware stages, extracting **Instruction-Level Parallelism (ILP)** from a sequential program stream without requiring multi-core hardware or explicit programmer intervention.

This module provides a publication-grade, mathematically rigorous, and comprehensive analysis of the classic 5-stage RISC pipeline, performance metrics (speedup, throughput, efficiency, and CPI), the taxonomy of pipeline hazards (structural, data, and control), operand forwarding hardware, dynamic branch prediction, and multi-cycle execution units, accompanied by step-by-step worked solutions for GATE CS examinations.

---

## 1. Principles of Instruction Pipelining

### 1.1 The Assembly Line Paradigm & Overlapped Execution

Consider an instruction executing across $k$ discrete operational phases. In a sequential (unpipelined) execution model, each instruction occupies the datapath for the sum of all individual stage delays. If each stage takes time $\tau$, an instruction requires $k \cdot \tau$ units of time. For a program of $n$ instructions, the total unpipelined execution time is:

$$ T_{\text{unpipelined}} = n \cdot k \cdot \tau $$

In a pipelined processor, once an instruction advances from stage 1 to stage 2, the next instruction immediately enters stage 1. Pipelining does not reduce the **latency** (total execution time) of an individual instruction; in fact, the latency of an individual instruction slightly increases due to pipeline register overhead. Instead, pipelining increases the **throughput** of the instruction workload by completing one instruction per clock cycle in the ideal steady state.

<div style="width: 100%; overflow-x: auto; white-space: nowrap; padding-bottom: 8px;">
$\text{Pipelined Flow: } [\text{Cycle } t: I_1 \text{ at WB}, \; I_2 \text{ at MEM}, \; I_3 \text{ at EX}, \; I_4 \text{ at ID}, \; I_5 \text{ at IF}] \longrightarrow [\text{Cycle } t+1: I_2 \text{ at WB}, \; I_3 \text{ at MEM}, \; I_4 \text{ at EX}, \; I_5 \text{ at ID}, \; I_6 \text{ at IF}]$
</div>

```mermaid
flowchart TD
    subgraph ExecutionParadigms["Comparison of Processor Execution Paradigms"]
        direction TB
        SEQ["<b>Unpipelined Execution</b><br/>Instruction N executes completely<br/>Instruction N+1 waits until N finishes<br/>Hardware utilization = 1/k"]
        PIPE["<b>Pipelined Execution</b><br/>k instructions in flight simultaneously<br/>Temporal parallelism via staged datapath<br/>Ideal throughput = 1 instruction/cycle"]
        SUPER["<b>Superscalar Execution</b><br/>Multiple instructions issued per cycle<br/>Spatial + Temporal parallelism<br/>Ideal throughput > 1 instruction/cycle"]
    end
```

---

### 1.2 The Classic 5-Stage RISC Pipelined Datapath

The canonical RISC pipeline (pioneered by MIPS and DLX) partitions instruction execution into five balanced stages:

1. **IF (Instruction Fetch)**:
   - The Program Counter ($PC$) provides the address to the Instruction Memory (or L1 Instruction Cache).
   - The fetched 32-bit machine instruction is captured into the **IF/ID** pipeline register.
   - The $PC$ is speculatively incremented by 4 ($PC \leftarrow PC + 4$) to point to the next sequential instruction.
2. **ID / RF (Instruction Decode & Register Fetch)**:
   - The instruction opcode and control fields are decoded by combinational control logic.
   - Operands are fetched in parallel from the dual-read-port Register File using source register specifiers ($RS1$, $RS2$).
   - The 16-bit or 12-bit immediate field is sign-extended to 32 bits.
   - Decoded operands and immediate values are latched into the **ID/EX** pipeline register.
3. **EX (Execute / Address Calculation)**:
   - For register-register ALU instructions, the Arithmetic Logic Unit evaluates the specified arithmetic or logical function on the two operands.
   - For memory access instructions (`LOAD` and `STORE`), the ALU adds the base register to the sign-extended immediate offset to compute the **Effective Address ($EA$)**.
   - For branch instructions, the branch target address is computed ($PC_{\text{target}} = PC_{\text{curr}} + \text{SignExt}(\text{Offset}) \times 4$), and branch condition flags (Zero, Sign, Overflow) are evaluated.
   - Results are latched into the **EX/MEM** pipeline register.
4. **MEM (Memory Access)**:
   - For `LOAD` instructions, the computed $EA$ is driven onto the Data Memory (or L1 Data Cache) address bus, and the retrieved data word is latched into the **MEM/WB** register.
   - For `STORE` instructions, the data word from $RS2$ is written into the Data Memory at address $EA$.
   - For standard ALU instructions, the ALU result simply passes transparently through the MEM stage to the MEM/WB register.
5. **WB (Write-Back)**:
   - The result originating from either the ALU (for arithmetic/logical instructions) or the Data Memory (for `LOAD` instructions) is written into the destination register ($RD$) within the Register File via its write port.

```mermaid
flowchart TD
    subgraph Stage1["Stage 1: Instruction Fetch (IF)"]
        direction TB
        PC["<b>Program Counter (PC)</b><br/>Address of Current Instruction"]
        ADD4["<b>PC Adder (+4)</b><br/>Sequential Next Address"]
        ICache["<b>L1 Instruction Cache</b><br/>Read 32-bit Instruction"]
        PC --> ICache
        PC --> ADD4
    end

    subgraph Reg1["IF/ID Pipeline Register"]
        direction TB
        R_IFID["Holds: Instruction Word, Incremented PC"]
    end

    subgraph Stage2["Stage 2: Instruction Decode & Register Fetch (ID)"]
        direction TB
        DEC["<b>Control Unit Decoder</b><br/>Generate Control Signals"]
        RF["<b>Register File (Dual Read)</b><br/>Read Regs: RS1, RS2"]
        SIGN["<b>Sign Extension Unit</b><br/>Extend Immediate Offset"]
    end

    subgraph Reg2["ID/EX Pipeline Register"]
        direction TB
        R_IDEX["Holds: Read Data 1, Read Data 2, SignExt Imm, RD, Control"]
    end

    subgraph Stage3["Stage 3: Execute / Effective Address (EX)"]
        direction TB
        ALUMUX["<b>ALU Input Multiplexers</b><br/>Select Register or Immediate"]
        ALU["<b>Arithmetic Logic Unit (ALU)</b><br/>Evaluate Operation or Compute EA"]
        BRADD["<b>Branch Target Adder</b><br/>Compute Target Address"]
        ALUMUX --> ALU
    end

    subgraph Reg3["EX/MEM Pipeline Register"]
        direction TB
        R_EXMEM["Holds: ALU Result, Store Data, Branch Target, RD, Control"]
    end

    subgraph Stage4["Stage 4: Memory Access (MEM)"]
        direction TB
        DCache["<b>L1 Data Cache</b><br/>Read (LOAD) or Write (STORE)"]
    end

    subgraph Reg4["MEM/WB Pipeline Register"]
        direction TB
        R_MEMWB["Holds: Memory Read Data, ALU Result, RD, Control"]
    end

    subgraph Stage5["Stage 5: Register Write-Back (WB)"]
        direction TB
        WBMUX["<b>Write-Back MUX</b><br/>Select ALU Result or Memory Data"]
        WBPORT["<b>Register File Write Port</b><br/>Commit Value to Destination RD"]
        WBMUX --> WBPORT
    end

    Stage1 --> Reg1 --> Stage2 --> Reg2 --> Stage3 --> Reg3 --> Stage4 --> Reg4 --> Stage5
```

---

### 1.3 Pipeline Registers, Latch Overhead & Clock Period Derivation

Each stage of a pipelined processor is physically separated by an edge-triggered **pipeline register** (or latch). These registers isolate combinational logic blocks, preventing signals from one stage from corrupting signals in adjacent stages before the clock edge occurs.

#### Mathematical Derivation of Clock Cycle Time ($\tau$)

Let a $k$-stage pipeline have individual combinational stage delays denoted by $\tau_1, \tau_2, \dots, \tau_k$. Let the setup time and propagation delay of the inter-stage pipeline registers combined be denoted by $d$ (latch overhead).

Because all stages in a synchronous pipeline are clocked by a common clock signal, the clock period $\tau$ cannot be shorter than the slowest stage delay plus the register overhead. Therefore:

$$ \boxed{\tau = \max_{1 \le i \le k}(\tau_i) + d} $$

The operating clock frequency $f_{\text{clock}}$ is the reciprocal of the clock period:

$$ f_{\text{clock}} = \frac{1}{\tau} = \frac{1}{\max(\tau_i) + d} $$

!!! warning "⚠️ Common Pitfall: Stage Imbalance & Bottlenecks"
    The slowest stage sets the clock period for the **entire processor**. If four stages take $1\text{ ns}$ each, but the memory stage takes $3\text{ ns}$, the clock period must be at least $3\text{ ns} + d$. During every clock cycle, the four faster stages complete their operations in $1\text{ ns}$ and remain completely idle for the remaining $2\text{ ns}$. Balancing stage latencies is the primary objective of pipeline logic synthesis.

---

### 1.4 Space-Time Diagrams: Fill, Steady-State, and Drain Phases

A **space-time diagram** plots pipeline stages along the vertical axis and discrete clock cycles along the horizontal axis, providing an exact visual representation of instruction flow.

For $n = 6$ independent instructions executing on a $k = 5$ stage pipeline:

$$
\begin{array}{|c|c|c|c|c|c|c|c|c|c|c|}
\hline
\text{Instruction} & C_1 & C_2 & C_3 & C_4 & C_5 & C_6 & C_7 & C_8 & C_9 & C_{10} \\
\hline
I_1 & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & & & & \\
I_2 & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & & & \\
I_3 & & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & & \\
I_4 & & & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & \\
I_5 & & & & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & \\
I_6 & & & & & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} \\
\hline
\end{array}
$$

The lifecycle of the pipeline consists of three distinct phases:

1. **Pipeline Fill Phase** ($C_1$ to $C_{k-1}$):
   The pipeline gradually fills with instructions. The first instruction requires $k$ full cycles to produce its completed result at cycle $k$.
2. **Steady-State Phase** ($C_k$ to $C_n$):
   All $k$ stages are concurrently active. Exactly one instruction completes and leaves the pipeline during every single clock cycle. The effective throughput in this phase is $1$ instruction per cycle.
3. **Pipeline Drain Phase** ($C_{n+1}$ to $C_{k+n-1}$):
   No new instructions enter the pipeline. The remaining $k-1$ instructions in flight exit sequentially until the datapath becomes entirely empty.

---

## 2. Mathematical Performance Metrics

### 2.1 Total Execution Time

To execute $n$ instructions on an ideal $k$-stage pipeline without stalls:
- The first instruction requires $k$ clock cycles to complete.
- Each of the remaining $(n - 1)$ instructions completes at the rate of $1$ instruction per cycle.

Thus, the total number of clock cycles required is:

$$ \text{Total Cycles} = k + (n - 1) $$

Multiplying by the clock cycle time $\tau$:

$$ \boxed{T_k = [k + (n - 1)] \cdot \tau} $$

For an unpipelined processor executing the same $n$ instructions where the total combinational logic delay is $\sum_{i=1}^k \tau_i$:

$$ T_1 = n \cdot \left( \sum_{i=1}^k \tau_i \right) $$

If the unpipelined machine uses a clock cycle equal to the sum of the balanced stage delays ($T_{\text{cycle}} = k \cdot \tau$), then:

$$ T_1 = n \cdot k \cdot \tau $$

---

### 2.2 Speedup Ratio ($S$)

The speedup $S$ achieved by a $k$-stage pipeline over an unpipelined processor is defined as:

$$ S = \frac{T_{\text{unpipelined}}}{T_{\text{pipelined}}} = \frac{T_1}{T_k} $$

Substituting the ideal cycle formulas (assuming identical clock cycle duration $\tau$):

$$ S = \frac{n \cdot k \cdot \tau}{[k + (n - 1)] \cdot \tau} = \frac{n \cdot k}{k + n - 1} $$

#### Asymptotic Speedup Limit

Taking the mathematical limit as the number of instructions $n \to \infty$:

$$ \boxed{S_{\infty} = \lim_{n \to \infty} \frac{n \cdot k}{k + n - 1} = \lim_{n \to \infty} \frac{k}{1 + \frac{k - 1}{n}} = k} $$

The maximum theoretical speedup achievable by a $k$-stage pipeline is strictly equal to the number of stages $k$.

#### Speedup with Unequal Stage Delays and Latch Overhead

In practical hardware, stages are neither perfectly balanced nor free of register overhead. Let the unpipelined delay be $T_{\text{unpipelined}} = \sum_{i=1}^k \tau_i$, and the pipelined cycle time be $\tau = \max(\tau_i) + d$. The real-world speedup is:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{S_{\text{real}} = \frac{n \cdot \sum_{i=1}^k \tau_i}{[k + (n - 1)] \cdot (\max_{1 \le i \le k}(\tau_i) + d)} \xrightarrow{n \to \infty} \frac{\sum_{i=1}^k \tau_i}{\max_{1 \le i \le k}(\tau_i) + d}} $$
</div>

Because $\max(\tau_i) > \frac{1}{k}\sum \tau_i$ when stages are unequal, and because $d > 0$, the practical speedup $S_{\text{real}}$ is always strictly less than $k$.

---

### 2.3 Throughput ($TP$)

**Throughput** measures the number of instructions completed per unit of time (e.g., instructions per second or MIPS):

$$ TP = \frac{n}{T_k} = \frac{n}{[k + (n - 1)] \cdot \tau} $$

As $n \to \infty$, the throughput approaches its asymptotic maximum:

$$ \boxed{TP_{\max} = \lim_{n \to \infty} \frac{n}{[k + (n - 1)] \cdot \tau} = \frac{1}{\tau} = f_{\text{clock}}} $$

In the steady state, the pipeline delivers one completed instruction every clock period $\tau$.

---

### 2.4 Pipeline Efficiency ($\eta$)

**Efficiency** measures the fractional utilization of the pipeline hardware over the duration of the workload. It is mathematically formulated as the ratio of actual speedup to maximum theoretical speedup $k$:

$$ \eta = \frac{S}{k} = \frac{n \cdot k}{k \cdot (k + n - 1)} = \frac{n}{k + n - 1} $$

Geometric interpretation:
- Total available stage-cycle slots in the space-time grid: $k \times [k + (n - 1)]$.
- Total active (utilized) stage-cycle slots: $n \times k$ (since each of the $n$ instructions occupies exactly $k$ stages).
- Ratio:

$$ \boxed{\eta = \frac{\text{Active Stage-Cycles}}{\text{Total Available Stage-Cycles}} = \frac{n \cdot k}{k \cdot [k + (n - 1)]} = \frac{n}{k + n - 1}} $$

Notice that:
- For $n = 1$: $\eta = \frac{1}{k + 1 - 1} = \frac{1}{k}$ (only one stage is active per cycle).
- As $n \to \infty$: $\lim_{n \to \infty} \eta = 1$ ($100\%$ hardware utilization).

---

### 2.5 Cycles Per Instruction (CPI) with Hazard Stalls

In an ideal pipeline without disruptions, one instruction completes every clock cycle, yielding an **Ideal $\text{CPI} = 1$**.

However, when hazards occur, the pipeline must insert idle cycles, known as **pipeline bubbles** or **stalls**. If an instruction workload experiences hazard stalls, the average CPI increases:

$$ \boxed{\text{Average CPI} = \text{CPI}_{\text{ideal}} + \sum_{j} (f_j \times s_j) = 1 + \sum_{j} (f_j \times s_j)} $$

where:
- $f_j$ is the frequency of occurrence of hazard type $j$ (expressed as a fraction of total instructions).
- $s_j$ is the number of stall cycles incurred by hazard type $j$.

The total program execution time is governed by the fundamental processor performance equation:

$$ \text{Execution Time} = \text{Instruction Count } (n) \times \text{CPI} \times \tau $$

$$ S_{\text{hazard}} = \frac{k}{1 + \text{Stalls per instruction}} \times \frac{\tau_{\text{unpipelined}}}{k \cdot \tau_{\text{pipelined}}} $$

---

## 3. Pipeline Hazards & Comprehensive Solutions

A **pipeline hazard** is any hardware or software condition that prevents the next instruction in the instruction stream from executing in its designated clock cycle. Hazards force the pipeline to stall, inserting bubbles and degrading performance below the ideal $\text{CPI} = 1$.

Pipeline hazards fall into three fundamental classes:

```mermaid
flowchart TD
    subgraph HazardTaxonomy["Classification of Pipeline Hazards"]
        direction TB
        H["<b>Pipeline Hazards</b><br/>Conditions preventing instruction advancement"]
        STRUCT["<b>1. Structural Hazards</b><br/>Resource hardware conflicts<br/>Multiple stages demand same unit"]
        DATA["<b>2. Data Hazards</b><br/>Instruction operand dependencies<br/>RAW, WAR, WAW conditions"]
        CTRL["<b>3. Control Hazards</b><br/>Branch & Jump instructions<br/>Next PC unknown at fetch stage"]
        H --> STRUCT
        H --> DATA
        H --> CTRL
    end
```

---

### 3.1 Structural Hazards (Resource Conflicts)

A **structural hazard** occurs when the hardware cannot support all possible combinations of instructions executing concurrently in the same clock cycle because two or more stages require access to the exact same physical hardware component simultaneously.

#### Primary Example: Unified Memory Access Conflict

Consider a processor with a single, unified memory bus (Von Neumann architecture) used for both instruction fetch and data operand access. In clock cycle 4 of a standard 5-stage pipeline:
- Instruction $I_4$ is in the **IF** stage (attempting to read the instruction word from memory).
- Instruction $I_1$ (a `LOAD` or `STORE`) is in the **MEM** stage (attempting to read or write a data operand in memory).

Because the single memory port can satisfy only one access per cycle, a structural conflict arises.

$$
\begin{array}{|c|c|c|c|c|c|c|}
\hline
\text{Instruction} & C_1 & C_2 & C_3 & C_4 & C_5 & C_6 \\
\hline
I_1 \text{ (LOAD)} & \text{IF} & \text{ID} & \text{EX} & \mathbf{MEM} & \text{WB} & \\
I_2 \text{ (ADD)}  & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} \\
I_3 \text{ (SUB)}  & & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} \\
I_4 \text{ (OR)}   & & & & \mathbf{IF \, (Conflict!)} & \text{Stall} & \text{IF} \\
\hline
\end{array}
$$

#### Architectural Solutions to Structural Hazards

1. **Harvard Memory Architecture (Cache Separation)**:
   Modern microprocessors split the L1 cache into two independent, physically separate caches:
   - **L1 Instruction Cache (I-Cache)**: Serviced exclusively by the IF stage.
   - **L1 Data Cache (D-Cache)**: Serviced exclusively by the MEM stage.
   Because both caches operate concurrently on independent internal buses, structural memory conflicts are completely eliminated.
2. **Dual-Ported Register File**:
   In cycle 5, $I_1$ writes to the register file in the **WB** stage, while $I_4$ reads operands from the register file in the **ID** stage. To prevent structural register hazards, register files are engineered with:
   - Independent physical read and write ports.
   - **Split-Phase Clocking**: Register writes are performed on the falling edge (or first half) of the clock cycle, while register reads occur on the rising edge (or second half). This ensures that if an instruction reads a register being written in the same cycle, it receives the updated value without stalling.
3. **Pipeline Interlocking & Bubble Insertion**:
   If a resource cannot be duplicated (such as an unpipelined floating-point hardware divider), the **Hazard Detection Unit** stalls the dependent instruction, forcing subsequent stages to execute a NOP (bubble) until the resource becomes free.

---

### 3.2 Data Hazards & Dependencies

A **data hazard** arises when instructions that are overlapped in execution exhibit data dependencies, and the pipeline order of operand access differs from the strict sequential program order.

#### Bernstein's Conditions and Dependency Classification

Let instruction $I_1$ precede $I_2$ in program order. Let $R(I)$ denote the set of input registers read by instruction $I$, and $W(I)$ denote the set of destination registers written by instruction $I$.

1. **Read-After-Write (RAW) — True Data Dependency**:
   
$$ W(I_1) \cap R(I_2) \ne \emptyset $$
   
   $I_2$ attempts to read a register before $I_1$ writes it. If $I_2$ fetches the operand before $I_1$ writes the updated result to the register file, $I_2$ receives stale data. **RAW is the most common hazard in pipelined execution.**
2. **Write-After-Read (WAR) — Anti-Dependency**:
   
$$ R(I_1) \cap W(I_2) \ne \emptyset $$
   
   $I_2$ attempts to write a destination register before $I_1$ has read its source operand. In the classic 5-stage in-order RISC pipeline, register reads always occur in Stage 2 (ID) and register writes always occur in Stage 5 (WB). Because $I_1$ enters Stage 2 long before $I_2$ reaches Stage 5, **WAR hazards can NEVER occur in an in-order 5-stage pipeline**. They occur only in out-of-order execution engines.
3. **Write-After-Write (WAW) — Output Dependency**:
   
$$ W(I_1) \cap W(I_2) \ne \emptyset $$
   
   $I_2$ attempts to write to a destination register before $I_1$ writes to it, threatening to leave the register with an outdated value. In the in-order 5-stage pipeline, all instructions write back in strict program order in Stage 5. Thus, **WAW hazards can NEVER occur in a standard in-order pipeline**, but they occur in pipelines with variable-latency multi-cycle functional units.
4. **Read-After-Read (RAR)**:
   
$$ R(I_1) \cap R(I_2) \ne \emptyset $$
   
   Both instructions read the same register. This is completely safe and represents no hazard.

---

### 3.3 Mitigation of RAW Data Hazards

#### Method 1: Hardware Stalls (Interlocking)

Without forwarding, if instruction $I_1$ writes to register $R_1$ and $I_2$ immediately reads $R_1$:
- $I_1$ computes the result in EX (Cycle 3) and commits it to the register file in WB (Cycle 5).
- $I_2$ needs the value of $R_1$ in its ID stage (Cycle 2).

Under split-phase register access (write in first half, read in second half of Cycle 5), $I_2$ cannot execute its ID stage until Cycle 5. The pipeline must insert **2 stall cycles (bubbles)**:

$$
\begin{array}{|l|c|c|c|c|c|c|c|}
\hline
\text{Instruction} & C_1 & C_2 & C_3 & C_4 & C_5 & C_6 & C_7 \\
\hline
I_1: \text{ADD } R_1, R_2, R_3 & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \mathbf{WB} & & \\
I_2: \text{SUB } R_4, R_1, R_5 & & \text{IF} & \text{Stall} & \text{Stall} & \mathbf{ID} & \text{EX} & \text{MEM} \\
\hline
\end{array}
$$

#### Method 2: Software NOP Insertion & Compiler Scheduling

The compiler can guarantee correct execution without hardware interlocking by either:
1. Inserting explicit `NOP` (No-Operation) machine instructions between dependent instructions.
2. **Instruction Rescheduling**: Finding independent instructions located elsewhere in the basic block and moving them between the producer and consumer instructions, filling the stall slots with useful work.

---

### 3.4 Operand Forwarding (Bypassing)

**Operand Forwarding** (or **Data Bypassing**) is a hardware optimization based on a fundamental insight: **the result of an ALU instruction is already physically computed at the end of the EX stage (Cycle 3)**.

Waiting until Stage 5 (WB) to write the result into the register file and then read it out in Stage 2 is an artificial delay caused by register file indirection. The result can be routed directly from the output of an execution stage to the input of a subsequent stage over dedicated internal data buses.

```mermaid
flowchart TD
    subgraph ForwardingPaths["Hardware Operand Forwarding Paths"]
        direction TB
        EXMEM["<b>EX/MEM Pipeline Register</b><br/>Contains ALU result just calculated"]
        MEMWB["<b>MEM/WB Pipeline Register</b><br/>Contains Memory Load data or older ALU result"]
        ALUIN["<b>ALU Input Multiplexer</b><br/>Controlled by Forwarding Unit"]
        
        EXMEM -->|"Forwarding Path 1 (ALU-to-ALU, 0 stalls)"| ALUIN
        MEMWB -->|"Forwarding Path 2 (MEM-to-ALU, 0 stalls)"| ALUIN
    end
```

#### Hardware Forwarding Unit Control Equations

The Forwarding Unit monitors the register specifiers in the pipeline registers:
- `ID/EX.RegisterRs1`, `ID/EX.RegisterRs2`: Source registers needed by the ALU in the EX stage.
- `EX/MEM.RegisterRd`: Destination register of the instruction currently in the MEM stage.
- `MEM/WB.RegisterRd`: Destination register of the instruction currently in the WB stage.

The multiplexer select signals (`ForwardA` and `ForwardB`) are generated by combinational logic:

1. **EX Hazard (Forwarding from EX/MEM to EX)**:
   The instruction in the EX stage depends on the immediately preceding instruction currently in the MEM stage:

$$ \text{ForwardA} = 10 \quad \mathbf{if} \quad \Big( \text{EX/MEM.RegWrite} \land (\text{EX/MEM.RegisterRd} \ne 0) \land (\text{EX/MEM.RegisterRd} = \text{ID/EX.RegisterRs1}) \Big) $$

2. **MEM Hazard (Forwarding from MEM/WB to EX)**:
   The instruction in the EX stage depends on the instruction two cycles ahead (currently in the WB stage), and the hazard is not already satisfied by the EX hazard condition:

   <div style="overflow-x: auto; overflow-y: hidden;">
$$ \text{ForwardA} = 01 \quad \mathbf{if} \quad \Big( \text{MEM/WB.RegWrite} \land (\text{MEM/WB.RegisterRd} \ne 0) \land \neg(\text{EX Hazard on Rs1}) \land (\text{MEM/WB.RegisterRd} = \text{ID/EX.RegisterRs1}) \Big) $$
   </div>

*(Identical equations govern `ForwardB` using `ID/EX.RegisterRs2`.)*

#### Forwarding Case Analysis

##### Case 1: ALU-to-ALU Dependency (Zero Stalls)

When an ALU instruction is followed immediately by another ALU instruction dependent on its result:
```assembly
ADD R1, R2, R3    # R1 computed in EX (Cycle 3)
SUB R4, R1, R5    # Needs R1 in EX (Cycle 4)
```
At Cycle 4, `ADD` is in the MEM stage (its result sits in the `EX/MEM` register). `SUB` is in the EX stage. The Forwarding Unit routes the result from `EX/MEM` directly to the ALU input.

$$ \boxed{\text{Stalls Incurred} = 0} $$

##### Case 2: The Load-Use Data Hazard (One Unavoidable Stall)

Consider a memory load followed immediately by an ALU instruction that reads the loaded register:
```assembly
LOAD R1, 0(R2)    # Memory data valid ONLY at end of MEM (Cycle 4)
ADD  R3, R1, R4    # Needs R1 at start of EX (Cycle 4)
```
In Cycle 4, the `LOAD` instruction is currently in the MEM stage accessing the data cache; its data will not be available until the very end of Cycle 4. The dependent `ADD` instruction requires this value at the beginning of Cycle 4 to perform its ALU operation.

Because hardware cannot travel backwards in time, **even with operand forwarding, a Load-Use dependency requires exactly 1 unavoidable stall cycle (bubble)**:

$$
\begin{array}{|l|c|c|c|c|c|c|c|c|}
\hline
\text{Instruction} & C_1 & C_2 & C_3 & C_4 & C_5 & C_6 & C_7 & C_8 \\
\hline
\text{LOAD } R_1, 0(R_2) & \text{IF} & \text{ID} & \text{EX} & \mathbf{MEM} & \text{WB} & & & \\
\text{ADD } R_3, R_1, R_4 & & \text{IF} & \text{ID} & \mathbf{Stall} & \mathbf{EX} & \text{MEM} & \text{WB} & \\
\text{SUB } R_5, R_3, R_6 & & & \text{IF} & \text{Stall} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} \\
\hline
\end{array}
$$

At Cycle 5, the data loaded from memory is latched in the `MEM/WB` register and forwarded directly to the ALU input of `ADD` in its delayed EX stage.

##### Case 3: Load-to-Store Forwarding (Zero Stalls!)

Now examine a `LOAD` followed immediately by a `STORE` where the loaded register is the data to be stored into memory:
```assembly
LOAD  R1, 0(R2)    # Loads R1 from memory (available at end of MEM, Cycle 4)
STORE R1, 0(R3)    # Stores R1 into memory
```

!!! tip "💡 Architectural Insight: Why Load-to-Store Incurs ZERO Stalls"
    Examine what the `STORE` instruction actually executes in its stages:
    - In **EX (Cycle 4)**: The ALU calculates the memory write address by adding `0 + R3`. It does **NOT** need the data value $R_1$ during the EX stage!
    - In **MEM (Cycle 5)**: The `STORE` instruction finally needs $R_1$ to drive the data input lines of the data cache.
    
    Because the `LOAD` completes its MEM stage at the end of Cycle 4, the data $R_1$ is available in the `MEM/WB` register at Cycle 5. It can be forwarded directly from the `MEM/WB` register to the Data Memory write input for the `STORE` in Cycle 5!
    
    $$ \boxed{\text{Load-to-Store Stalls} = 0} $$

---

### 3.5 Control Hazards (Branch Hazards)

A **control hazard** (or branch hazard) occurs when the processor cannot determine the address of the next instruction to fetch because a conditional branch or unconditional jump has been fetched, but the branch outcome (taken vs not-taken) and target address have not yet been evaluated.

#### Branch Penalty Derivation

Let $K_{\text{resolve}}$ denote the pipeline stage in which the branch condition and target address are fully resolved:

$$ \boxed{\text{Branch Penalty (Stall Cycles)} = K_{\text{resolve}} - 1} $$

- **Resolution in EX Stage (Stage 3)**:
  In a standard pipeline, the ALU computes the branch target and evaluates the condition in the EX stage (Stage 3). The new $PC$ can only be updated at the end of Stage 3. Instructions fetched in Cycles 2 and 3 must be discarded (flushed).
  
$$ \text{Branch Penalty} = 3 - 1 = 2 \text{ stall cycles (bubbles)} $$

- **Resolution in ID Stage (Stage 2)**:
  By adding dedicated hardware to the ID stage—specifically, a branch target adder ($PC + \text{Offset}$) and an early equality comparator ($RS1 == RS2$)—the branch decision is made in Stage 2. Only the single instruction fetched during Cycle 2 needs to be flushed if the branch is taken.
  
$$ \text{Branch Penalty} = 2 - 1 = 1 \text{ stall cycle (bubble)} $$

---

### 3.6 Branch Hazard Mitigation Strategies

#### 1. Branch Delay Slots (Delayed Branching)

In architectures with **branch delay slots** (such as classic MIPS and SPARC), the instruction physically located immediately after a branch instruction is *always executed*, regardless of whether the branch is taken or not taken.

If the branch penalty is 1 cycle, exactly 1 delay slot is exposed to the compiler. The compiler attempts to schedule a useful instruction into this slot:

```mermaid
flowchart TD
    subgraph DelaySlotScheduling["Compiler Scheduling Strategies for Branch Delay Slots"]
        direction TB
        S1["<b>Strategy 1: From Before Branch</b><br/>Move independent instruction prior to branch into slot<br/>Always valid, 100% performance improvement"]
        S2["<b>Strategy 2: From Target Address</b><br/>Copy instruction from branch destination into slot<br/>Valuable when branch is taken with high probability"]
        S3["<b>Strategy 3: From Fall-Through</b><br/>Copy next sequential instruction into slot<br/>Valuable when branch is predominantly not-taken"]
    end
```

If the compiler cannot find an independent instruction to schedule, it must insert a `NOP`, forfeiting the optimization.

#### 2. Static Branch Prediction

Static prediction relies on compile-time heuristics fixed into hardware:
- **Predict Never Taken**: The CPU always fetches the next sequential instruction ($PC + 4$). If the branch is taken, the speculatively fetched instructions are flushed, incurring the branch penalty.
- **Predict Always Taken**: The CPU always fetches from the branch target address. (Note: Only feasible if the branch target address can be calculated prior to decoding).
- **Direction-Based (BTFNT — Backward Taken, Forward Not Taken)**:
  - Backward branches (negative offsets) loop back to earlier code and are predicted **Taken**.
  - Forward branches (positive offsets) typically guard error-handling or conditional blocks and are predicted **Not Taken**.

#### 3. Dynamic Branch Prediction: 1-Bit vs 2-Bit Saturating Counters

Dynamic branch prediction uses run-time execution history stored in hardware tables to predict the outcome of future branches.

##### The 1-Bit Dynamic Predictor and the "Loop Double-Stall" Problem

A 1-bit predictor records the last outcome of the branch ($1 = \text{Taken}, 0 = \text{Not Taken}$).
Consider a loop that executes $N = 10$ times:
1. On the very first iteration, if initialized to Not-Taken, it mispredicts (1st misprediction).
2. For iterations 2 through 10, it correctly predicts Taken.
3. On loop exit (iteration 11), the branch is Not-Taken, so it mispredicts again (2nd misprediction).
4. When the loop is re-entered later, the stored state is Not-Taken, so it mispredicts on the first iteration once again!

A 1-bit predictor mispredicts **twice** for every loop execution (at entry and exit), achieving an accuracy of only $\frac{N - 2}{N}$.

##### The 2-Bit Saturating Counter State Machine (Hysteresis)

To eliminate the double-misprediction penalty, Jim Smith (1981) introduced the **2-bit saturating up/down counter**. The predictor requires *two consecutive mispredictions* to invert its prediction choice, providing architectural **hysteresis**.

The four states are encoded as:
- **00**: Strongly Not Taken (Predict Not-Taken)
- **01**: Weakly Not Taken (Predict Not-Taken)
- **10**: Weakly Taken (Predict Taken)
- **11**: Strongly Taken (Predict Taken)

```mermaid
flowchart TD
    subgraph TwoBitPredictor["2-Bit Saturating Counter State Transition Machine"]
        direction TB
        S00["<b>00</b><br/>Strongly Not Taken<br/>(Predict: Not Taken)"]
        S01["<b>01</b><br/>Weakly Not Taken<br/>(Predict: Not Taken)"]
        S10["<b>10</b><br/>Weakly Taken<br/>(Predict: Taken)"]
        S11["<b>11</b><br/>Strongly Taken<br/>(Predict: Taken)"]
        
        S00 -->|"Taken"| S01
        S00 -->|"Not Taken"| S00
        
        S01 -->|"Taken"| S10
        S01 -->|"Not Taken"| S00
        
        S10 -->|"Taken"| S11
        S10 -->|"Not Taken"| S01
        
        S11 -->|"Taken"| S11
        S11 -->|"Not Taken"| S10
    end
```

State transition dynamics:
- When a branch is **Taken**, the counter increments toward $11$: $\min(\text{State} + 1, 3)$.
- When a branch is **Not Taken**, the counter decrements toward $00$: $\max(\text{State} - 1, 0)$.
- **Loop Exit Behavior**: When a loop of $N$ iterations exits, the state transitions from $11 \to 10$. It mispredicts only **once** on exit. When the loop runs again, the initial state is $10$ (Weakly Taken), which correctly predicts Taken on the very first iteration!

---

### 3.7 Branch Target Buffer (BTB)

Even with an accurate branch predictor, the processor must know the **target address** to fetch the destination instruction in Cycle 2. If the processor must wait until the target address is calculated in ID or EX, a 1-cycle bubble is incurred even on a correctly predicted branch!

A **Branch Target Buffer (BTB)** is a high-speed, fully associative or set-associative cache indexed by the instruction address ($PC$) during the **IF** stage:

```mermaid
flowchart TD
    subgraph BTBOperation["Branch Target Buffer (BTB) Lookup in IF Stage"]
        direction TB
        IFPC["Current PC (IF Stage)"] --> BTBLOOK["Search BTB by PC"]
        BTBLOOK --> HIT{"Is PC in BTB?<br/>(BTB Hit?)"}
        HIT -->|"Yes (Hit)"| PRED{"Prediction Bits<br/>Taken?"}
        PRED -->|"Yes"| TARGET["Next PC &larr; Target Address from BTB<br/>(Zero Delay Bubble!)"]
        PRED -->|"No"| SEQ1["Next PC &larr; PC + 4"]
        HIT -->|"No (Miss)"| SEQ2["Next PC &larr; PC + 4<br/>(Standard Sequential Fetch)"]
    end
```

#### Mathematical Formulation of Effective CPI with BTB

Let:
- $f_b$: Frequency of branch instructions in the program.
- $P_{\text{hit}}$: Probability that a branch instruction hits in the BTB.
- $P_{\text{acc}}$: Prediction accuracy of the branch predictor on a BTB hit.
- $P_{\text{taken}}$: Actual probability that a branch is taken.
- Penalties:
  - $\text{Penalty}_{\text{hit, correct}} = 0$ stall cycles.
  - $\text{Penalty}_{\text{hit, mispred}} = K_{\text{resolve}} - 1$ stall cycles (pipeline flush).
  - $\text{Penalty}_{\text{miss, taken}} = K_{\text{resolve}} - 1$ stall cycles (target must be computed and fetched).
  - $\text{Penalty}_{\text{miss, not-taken}} = 0$ stall cycles (sequential fall-through was correct).

The effective CPI of the processor is:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{CPI}_{\text{eff}} = 1 + f_b \cdot \Big[ P_{\text{hit}} \cdot (1 - P_{\text{acc}}) \cdot (K_{\text{resolve}} - 1) + (1 - P_{\text{hit}}) \cdot P_{\text{taken}} \cdot (K_{\text{resolve}} - 1) \Big]} $$
</div>

---

### 3.8 Multi-Cycle Operations & Out-of-Order Execution Hazards

In real-world processors, floating-point and integer multiplication/division instructions cannot complete their combinational logic within a single short clock cycle. Microprocessors integrate heterogeneous execution pipelines:

| Functional Unit | Number of Stages | Pipelined? | Execution Latency |
| :--- | :---: | :---: | :---: |
| **Integer ALU** | 1 | Yes | 1 cycle |
| **Data Memory (Load/Store)** | 1 | Yes | 1 cycle (cache hit) |
| **FP / Integer Multiplier** | 4 | Yes | 4 cycles |
| **FP / Integer Divider** | 24 | **No** (Iterative) | 24 cycles |

#### Hazards Introduced by Multi-Cycle Units

1. **Structural Hazards on Unpipelined Units**:
   Because the divider is unpipelined, no new divide instruction can be issued for 24 consecutive cycles.
2. **Structural Hazards on the WB Stage**:
   Because instructions take varying numbers of cycles to execute, two distinct instructions issued at different times may arrive at the **WB** stage simultaneously, demanding access to the single register write port in the same cycle!
3. **Write-After-Write (WAW) Hazards**:
   Consider:
   ```assembly
   I1: DIV.D  F0, F2, F4    # Takes 24 cycles to write F0
   I2: ADD.D  F0, F6, F8    # Takes 2 cycles to write F0
   ```
   If $I_2$ finishes and writes its result to $F_0$ in Cycle 4, and $I_1$ finishes and writes to $F_0$ in Cycle 26, the register file will end up holding the obsolete result of $I_1$ instead of $I_2$!
4. **Imprecise Exceptions**:
   If $I_1$ causes an arithmetic floating-point overflow at Cycle 20, but $I_2$ has already committed its result to the register file at Cycle 4, the architectural state cannot be rolled back to the exact boundary before $I_1$. Modern processors resolve this using a **Reorder Buffer (ROB)** that forces all instructions to commit in strict program order.

---

## 4. Pen-and-Paper Execution Guides & Mental Shortcuts

### 4.1 The Universal Pipeline Cycle Formula

To solve any GATE question asking for the total number of clock cycles to execute $n$ instructions on a $k$-stage pipeline with hazard stalls:

$$ \boxed{\text{Total Cycles} = k + (n - 1) + \sum \text{Stalls}} $$

- Without stalls: $\text{Cycles} = k + n - 1$.
- With stalls: Simply add the exact count of stall bubble cycles injected into the pipeline!

---

### 4.2 Distance Rules for RAW Data Dependencies

Let the **instruction distance** $D$ between producer instruction $I_1$ and consumer instruction $I_2$ be the difference in their program order indices ($D = \text{Index}(I_2) - \text{Index}(I_1)$):

#### Summary Matrix of RAW Stall Penalties

| Dependency Type | Without Operand Forwarding | With Operand Forwarding |
| :--- | :---: | :---: |
| **ALU $\to$ ALU ($D = 1$)** | 2 stalls | **0 stalls** |
| **ALU $\to$ ALU ($D = 2$)** | 1 stall | **0 stalls** |
| **ALU $\to$ ALU ($D \ge 3$)** | 0 stalls | **0 stalls** |
| **Load $\to$ ALU ($D = 1$)** | 2 stalls | **1 stall** (Load-Use) |
| **Load $\to$ ALU ($D = 2$)** | 1 stall | **0 stalls** |
| **Load $\to$ ALU ($D \ge 3$)** | 0 stalls | **0 stalls** |
| **Load $\to$ Store ($D = 1$)** | 2 stalls | **0 stalls** (Forward to MEM) |
| **ALU $\to$ Store ($D = 1$)** | 2 stalls | **0 stalls** |

---

## 5. Step-by-Step Worked GATE PYQs

### Question 1: Instruction Pipeline Trace with & without Forwarding (GATE 2024 Archetype)

Consider the following sequence of instructions executed on a 5-stage RISC pipeline (IF, ID, EX, MEM, WB):

```assembly
I1: ADD R1, R2, R3
I2: SUB R4, R1, R5
I3: AND R6, R1, R7
I4: OR  R8, R4, R6
```

Assume that the register file allows split-phase access (writes in the first half of the cycle, reads in the second half).

**Task**:
1. Calculate the total clock cycles required **without operand forwarding**.
2. Calculate the total clock cycles required **with operand forwarding**.

???+ example "Step-by-Step Solution: Pipeline Tracing"
    **Part 1: Without Operand Forwarding**
    
    Dependencies:
    - $I_2$ depends on $R_1$ produced by $I_1$. $I_1$ writes $R_1$ in WB (Cycle 5). $I_2$ can read $R_1$ in ID at Cycle 5 $\implies$ $I_2$ must stall in ID during Cycles 3 and 4 (**2 stalls**).
    - $I_3$ depends on $R_1$ produced by $I_1$. Because $I_2$ stalled, $I_3$ enters ID at Cycle 6, well after $I_1$ completed WB in Cycle 5 $\implies$ **0 additional stalls** for $R_1$.
    - $I_4$ depends on $R_4$ (from $I_2$) and $R_6$ (from $I_3$). $I_2$ writes $R_4$ at Cycle 8. $I_3$ writes $R_6$ at Cycle 9. Therefore, $I_4$ cannot complete its ID stage until Cycle 9 $\implies$ $I_4$ must stall in ID during Cycles 7 and 8 (**2 stalls**).
    
    $$
    \begin{array}{|c|c|c|c|c|c|c|c|c|c|c|c|}
    \hline
    \text{Inst} & C_1 & C_2 & C_3 & C_4 & C_5 & C_6 & C_7 & C_8 & C_9 & C_{10} & C_{11} \\
    \hline
    I_1 & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & & & & & \\
    I_2 & & \text{IF} & \text{d} & \text{d} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & & \\
    I_3 & & & & & \text{IF} & \text{ID} & \text{EX} & \text{MEM} & \text{WB} & & \\
    I_4 & & & & & & \text{IF} & \text{d} & \text{d} & \text{ID} & \text{EX} & \text{MEM} \dots \\
    \hline
    \end{array}
    $$
    
    Total stalls $= 2 + 2 = 4$ stalls.
    
    $$ \text{Total Cycles (No Forwarding)} = k + (n - 1) + \sum \text{Stalls} = 5 + (4 - 1) + 4 = \mathbf{12 \text{ cycles}} $$
    
    ---
    
    **Part 2: With Operand Forwarding**
    
    Dependencies:
    - $I_1 \to I_2$ on $R_1$: ALU-to-ALU dependency. Forwarded directly from EX/MEM to EX. $\implies$ **0 stalls**.
    - $I_1 \to I_3$ on $R_1$: ALU-to-ALU ($D = 2$). Forwarded from MEM/WB to EX. $\implies$ **0 stalls**.
    - $I_2, I_3 \to I_4$ on $R_4, R_6$: ALU-to-ALU dependencies. Forwarded directly. $\implies$ **0 stalls**.
    
    Total stalls with forwarding $= 0$.
    
    $$ \text{Total Cycles (With Forwarding)} = 5 + (4 - 1) + 0 = \mathbf{8 \text{ cycles}} $$

---

### Question 2: Pipeline Speedup & Bottleneck Stage Splitting (GATE 2025 Archetype)

A non-pipelined processor has five execution stages with delays of $180\text{ ps}$, $120\text{ ps}$, $220\text{ ps}$, $160\text{ ps}$, and $140\text{ ps}$ respectively. The processor is converted into a 5-stage pipeline by inserting pipeline registers, each having an overhead delay of $20\text{ ps}$.

1. Calculate the clock period and speedup for a large number of instructions ($n \to \infty$).
2. If the slowest stage is split into two perfectly balanced sub-stages with an additional pipeline register of $20\text{ ps}$, calculate the new clock period and the percentage increase in speedup.

???+ example "Step-by-Step Solution: Stage Splitting Analysis"
    **Step 1: Original 5-Stage Pipeline**
    - Unpipelined execution time:
    
    $$ T_{\text{unpipelined}} = 180 + 120 + 220 + 160 + 140 = 820\text{ ps} $$
    
    - The slowest stage is $\tau_3 = 220\text{ ps}$.
    - Pipelined clock period:
    
    $$ \tau = \max(\tau_i) + d = 220 + 20 = 240\text{ ps} $$
    
    - Asymptotic Speedup $S_1$:
    
    $$ S_1 = \frac{T_{\text{unpipelined}}}{\tau} = \frac{820}{240} \approx \mathbf{3.417} $$
    
    ---
    
    **Step 2: Splitting the Bottleneck Stage**
    - Stage 3 ($220\text{ ps}$) is split into two equal sub-stages:
    
    $$ \tau_{3a} = \frac{220}{2} = 110\text{ ps}, \quad \tau_{3b} = 110\text{ ps} $$
    
    - The new stage delays are: $\{180, 120, 110, 110, 160, 140\}\text{ ps}$ ($k = 6$ stages).
    - The new bottleneck stage is Stage 1 with delay $\tau_{\text{new\_max}} = 180\text{ ps}$.
    - New clock period:
    
    $$ \tau_{\text{new}} = \max(\tau_i) + d = 180 + 20 = \mathbf{200\text{ ps}} $$
    
    - New Asymptotic Speedup $S_2$:
    
    $$ S_2 = \frac{820}{200} = \mathbf{4.100} $$
    
    ---
    
    **Step 3: Percentage Increase in Speedup**
    
    $$ \text{Percentage Increase} = \frac{S_2 - S_1}{S_1} \times 100\% = \frac{4.100 - 3.417}{3.417} \times 100\% = \mathbf{19.99\% \approx 20\%} $$

---

### Question 3: 2-Bit Dynamic Branch Predictor Loop Simulation (GATE 2022 / 2026 Archetype)

A branch instruction located inside a loop exhibits the following repeating execution pattern of branch outcomes over successive iterations:

$$ T, \; T, \; T, \; NT, \; T, \; T, \; T, \; NT, \; \dots $$

(where $T$ denotes Taken, and $NT$ denotes Not Taken).

The branch is predicted using a **2-bit saturating counter** with the following state encodings:
- $00$: Strongly Not Taken
- $01$: Weakly Not Taken
- $10$: Weakly Taken
- $11$: Strongly Taken

Assume the initial predictor state is **$00$ (Strongly Not Taken)**. Determine the prediction accuracy of the predictor across the first 8 branch occurrences (two complete periods).

???+ example "Step-by-Step Solution: State Machine Traversal Trace"
    We trace the state machine step by step:
    - Prediction Rule: Predict $T$ if state $\in \{10, 11\}$. Predict $NT$ if state $\in \{00, 01\}$.
    - Update Rule: $T \implies \min(\text{State} + 1, 3)$; $NT \implies \max(\text{State} - 1, 0)$.

    $$
    \begin{array}{|c|c|c|c|c|c|}
    \hline
    \text{Iteration} & \text{Current State} & \text{Prediction} & \text{Actual Outcome} & \text{Result} & \text{Next State} \\
    \hline
    1 & 00\text{ (SNT)} & NT & T & \text{Misprediction} & 01\text{ (WNT)} \\
    2 & 01\text{ (WNT)} & NT & T & \text{Misprediction} & 10\text{ (WT)} \\
    3 & 10\text{ (WT)}  & T  & T & \mathbf{Correct}     & 11\text{ (ST)} \\
    4 & 11\text{ (ST)}  & T  & NT & \text{Misprediction} & 10\text{ (WT)} \\
    \hline
    5 & 10\text{ (WT)}  & T  & T & \mathbf{Correct}     & 11\text{ (ST)} \\
    6 & 11\text{ (ST)}  & T  & T & \mathbf{Correct}     & 11\text{ (ST)} \\
    7 & 11\text{ (ST)}  & T  & T & \mathbf{Correct}     & 11\text{ (ST)} \\
    8 & 11\text{ (ST)}  & T  & NT & \text{Misprediction} & 10\text{ (WT)} \\
    \hline
    \end{array}
    $$

    **Evaluation**:
    - Period 1 (Iterations 1–4): $1$ correct, $3$ mispredictions.
    - Period 2 (Iterations 5–8): $3$ correct, $1$ misprediction (steady-state pattern established!).
    - Total correct across 8 iterations $= 1 + 3 = 4$.
    - Overall accuracy over first 8 iterations:

    $$ \text{Accuracy} = \frac{4}{8} \times 100\% = \mathbf{50\%} $$

    - Steady-state accuracy for all subsequent periods (every 4 iterations):

    $$ \text{Steady-State Accuracy} = \frac{3}{4} \times 100\% = \mathbf{75\%} $$

---

### Question 4: Effective CPI with BTB and Load Stalls (GATE 2023 Archetype)

A 5-stage pipelined processor runs at a clock frequency of $2\text{ GHz}$. The instruction mix of a benchmark program is as follows:
- $60\%$ ALU instructions (no stalls, full forwarding).
- $20\%$ Load instructions, of which $40\%$ are immediately followed by an instruction that uses the loaded operand.
- $20\%$ Conditional branch instructions.

The processor employs a Branch Target Buffer (BTB):
- The BTB hit rate is $80\%$.
- When a BTB hit occurs, the prediction accuracy is $90\%$.
- A correctly predicted branch incurs **0 stall cycles**.
- A mispredicted branch incurs a penalty of **2 stall cycles**.
- A branch that misses in the BTB incurs a penalty of **2 stall cycles** if the branch is taken, and **0 stall cycles** if not taken. Assume $65\%$ of branches are taken.

Calculate the effective CPI and the MIPS rating of the processor.

???+ example "Step-by-Step Solution: Effective CPI Formulation"
    **1. Stalls from Load Instructions**:
    - Frequency of loads $= 0.20$.
    - Fraction causing load-use stall $= 0.40$.
    - Load-use stall penalty $= 1$ cycle.
    
    $$ \text{Stall}_{\text{load}} = 0.20 \times 0.40 \times 1 = \mathbf{0.08 \text{ cycles/inst}} $$
    
    **2. Stalls from Branch Instructions**:
    - Frequency of branches $= 0.20$.
    - Branch Case A (BTB Hit, $80\%$):
      - Correct prediction ($90\%$): Penalty $= 0$.
      - Misprediction ($10\%$): Penalty $= 2$ cycles.
      
    $$ \text{Stall}_{\text{hit}} = 0.80 \times [0.90 \times 0 + 0.10 \times 2] = 0.80 \times 0.20 = 0.16 \text{ cycles} $$
      
    - Branch Case B (BTB Miss, $20\%$):
      - Branch taken ($65\%$): Penalty $= 2$ cycles.
      - Branch not taken ($35\%$): Penalty $= 0$ cycles.
      
    $$ \text{Stall}_{\text{miss}} = 0.20 \times [0.65 \times 2 + 0.35 \times 0] = 0.20 \times 1.30 = 0.26 \text{ cycles} $$
      
    - Total average branch stalls per branch instruction:
    
    $$ \text{Stalls per branch} = 0.16 + 0.26 = 0.42 \text{ cycles} $$
    
    - Contribution to program CPI:
    
    $$ \text{Stall}_{\text{branch}} = 0.20 \times 0.42 = \mathbf{0.084 \text{ cycles/inst}} $$
    
    **3. Effective CPI**:
    
    $$ \text{CPI}_{\text{eff}} = 1 + \text{Stall}_{\text{load}} + \text{Stall}_{\text{branch}} = 1 + 0.08 + 0.084 = \mathbf{1.164} $$
    
    **4. MIPS Rating**:
    
    $$ \text{MIPS} = \frac{f_{\text{clock}}}{\text{CPI}_{\text{eff}} \times 10^6} = \frac{2 \times 10^9}{1.164 \times 10^6} \approx \mathbf{1718.21 \text{ MIPS}} $$

---

## 6. Common Pitfalls & Antipatterns

!!! danger "⚠️ Trap 1: The Load-to-Store Zero Stall Trap"
    Many students assume that *any* instruction following a `LOAD` that references the loaded register must incur a 1-cycle stall.
    
    **Truth**: If the instruction following `LOAD R1, 0(R2)` is a `STORE R1, 0(R3)`, the stall count is **strictly ZERO**. The store requires $R_1$ at its MEM stage (to write into memory), not at its EX stage (which only adds `0 + R3`). Data is forwarded directly from the load's MEM/WB buffer to the store's MEM stage!

!!! warning "⚠️ Trap 2: Neglecting Latch Overhead in Speedup Limits"
    When questions ask for the maximum speedup of a $k$-stage pipeline with latch delay $d$, students frequently answer $k$.
    
    **Truth**: $S_{\max} = k$ holds *only* if latch delay $d = 0$ and stages are perfectly balanced. When $d > 0$:
    
    $$ S_{\max} = \frac{\sum \tau_i}{\max(\tau_i) + d} < k $$

!!! warning "⚠️ Trap 3: Confusing Branch Penalty with Branch Resolution Stage"
    If a branch is resolved in Stage $K$, the penalty is **$K - 1$**, not $K$.
    
    **Truth**: At the cycle when the branch reaches Stage $K$, exactly $K - 1$ instructions have entered the pipeline behind it. Those $K - 1$ instructions must be discarded. If branch resolves in Stage 3 (EX), the penalty is $3 - 1 = 2$ bubbles.

!!! tip "💡 Trap 4: WAR & WAW Hazards in In-Order Pipelines"
    Exam questions occasionally ask how many WAR or WAW hazards occur in a standard 5-stage in-order RISC pipeline.
    
    **Truth**: The answer is **ZERO**. In an in-order pipeline, all register reads occur strictly in Stage 2, and all register writes occur strictly in Stage 5. Because an instruction cannot overtake an earlier instruction, neither WAR nor WAW hazards can physically occur. They exist only in out-of-order execution engines (Tomasulo's algorithm, scoreboard) or pipelines with multi-cycle functional units.

---

## 7. Summary Cheat Sheet & Formula Compendium

| Metric / Parameter | Formal Mathematical Definition | Asymptotic Limit ($n \to \infty$) |
| :--- | :---: | :---: |
| **Clock Cycle Time ($\tau$)** | $\max_{1 \le i \le k}(\tau_i) + d$ | Independent of $n$ |
| **Execution Time ($T_k$)** | $[k + (n - 1)] \cdot \tau$ | — |
| **Speedup ($S$)** | $\frac{n \cdot k}{k + n - 1}$ (ideal balanced) | $S \to k$ |
| **Speedup ($S_{\text{real}}$)** | $\frac{n \sum \tau_i}{[k + (n - 1)](\max \tau_i + d)}$ | $\frac{\sum \tau_i}{\max \tau_i + d}$ |
| **Throughput ($TP$)** | $\frac{n}{[k + (n - 1)] \tau}$ | $TP \to \frac{1}{\tau} = f_{\text{clock}}$ |
| **Pipeline Efficiency ($\eta$)** | $\frac{S}{k} = \frac{n}{k + n - 1}$ | $\eta \to 1 \quad (100\%)$ |
| **Average CPI** | $1 + \sum (f_j \times s_j)$ | $\text{Ideal CPI} = 1$ |
| **Branch Penalty** | $K_{\text{resolve}} - 1$ | 2 stalls (EX) / 1 stall (ID) |
| **Load-Use Stall** | 1 stall cycle | Unavoidable with forwarding |
| **Load-to-Store Stall** | **0 stall cycles** | Forwarded to MEM stage |
