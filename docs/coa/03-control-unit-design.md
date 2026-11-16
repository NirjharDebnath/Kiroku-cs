# 03. Control Unit Design

The **Control Unit (CU)** is the nerve center of the Central Processing Unit. While the arithmetic logic unit and internal data buses constitute the physical data-routing machinery, the control unit orchestrates the entire system. It issues precisely timed binary control signals that open and close multiplexers, latch data into registers, select ALU operational primitives, and initiate memory transactions.

At the silicon layer, control unit design represents a classical engineering trade-off between execution speed, circuit complexity, silicon area, and architectural flexibility. Modern computer architects master two fundamental control paradigms: **Hardwired Control Units** (fast, combinational, static, prevalent in RISC) and **Microprogrammed Control Units** (flexible, memory-driven, structured, prevalent in CISC), alongside advanced optimizations such as **Vertical Encoding** and **Nano-programming**.

---

## 1. Principles of Control Unit Operation

### 1.1 The Role of the Control Unit in Instruction Execution

The central task of the CPU is the cyclic execution of machine instructions. Every machine instruction (e.g., `ADD R1, R2`, `LOAD R3, [R4]`, `BEQ R1, R2, Label`) is decomposed into a temporal sequence of elementary hardware operations termed **micro-operations ($\mu$-ops)**. 

A micro-operation is an atomic physical transition that executes within a single clock cycle, such as transferring data across an internal bus, incrementing a counter, or latching an ALU result.

<div style="width: 100%; overflow-x: auto; white-space: nowrap; padding-bottom: 8px;">
$\text{Instruction Cycle: } [\text{Fetch } (T_0, T_1, T_2)] \longrightarrow [\text{Decode Opcode } (T_2)] \longrightarrow [\text{Effective Address Computation } (T_3)] \longrightarrow [\text{Execute Micro-operations } (T_4, \dots, T_k)] \longrightarrow [\text{Check Interrupts / Reset}]$
</div>

At each discrete clock tick $t_i$, the control unit evaluates its internal state, the machine instruction opcode, and the condition flags (e.g., Zero $Z$, Carry $C$, Sign $S$, Overflow $V$), and emits a binary **control signal vector**:

$$ \mathbf{C}(t) = \begin{bmatrix} c_1(t) & c_2(t) & c_3(t) & \dots & c_K(t) \end{bmatrix}^T \in \{0, 1\}^K $$

where $c_j(t) = 1$ activates a specific hardware control point in the datapath:
- **Register Gating Signals**: $R_{in}$ (latches data from the bus into register $R$) and $R_{out}$ (enables tri-state bus drivers to place $R$'s contents onto the bus).
- **ALU Control Signals**: Function select lines ($ADD, SUB, AND, OR, XOR, SHL, SHR$).
- **System Bus Controls**: Memory Read ($\overline{MEMR}$), Memory Write ($\overline{MEMW}$), I/O Read ($\overline{IOR}$), I/O Write ($\overline{IOW}$).
- **Sequencing Controls**: Clear sequence counter ($CLR$), increment program counter ($PC_{in}, PC_{out}, INC_{PC}$).

---

### 1.2 Classical Control Taxonomies: Hardwired vs Microprogrammed

Control units are fundamentally divided into two major architectural philosophies:

```mermaid
flowchart TD
    subgraph ControlTaxonomy["Control Unit Design Methodologies"]
        direction TB
        CU["<b>Control Unit Architecture</b><br/>Generates Control Vector C(t)"]
        HW["<b>Hardwired Control</b><br/>Combinational Logic + Decoders + Flip-Flops<br/>Speed-Optimized (RISC)"]
        MP["<b>Microprogrammed Control</b><br/>Control Memory (ROM) + Sequencer Logic<br/>Flexibility-Optimized (CISC)"]
        CU --> HW
        CU --> MP
        MP --> HMP["<b>Horizontal Microprogramming</b><br/>1 Bit per Control Point (Unencoded)"]
        MP --> VMP["<b>Vertical Microprogramming</b><br/>Grouped Fields + Binary Decoders"]
        VMP --> NMP["<b>Nano-programming</b><br/>Two-Level Control Store (Pointers + Nano-Store)"]
    end
```

#### Comprehensive Architectural Comparison Matrix

| Architectural Attribute | Hardwired Control Unit | Microprogrammed Control Unit |
| :--- | :--- | :--- |
| **Underlying Mechanism** | Fixed combinational logic gates, decoders, and finite state machine (FSM) flip-flops. | Microprograms stored in high-speed Read-Only Memory (Control Store). |
| **Execution Speed** | Extremely fast (limited only by gate propagation delay, typically $< 1\text{ ns}$). | Slower (governed by ROM access latency, typically $2\times\text{--}5\times$ slower than logic gates). |
| **Instruction Set Affinity** | **RISC** architectures (MIPS, ARM, RISC-V) with simple, uniform instructions. | **CISC** architectures (Intel x86, VAX, IBM System/360) with complex addressing modes. |
| **Flexibility & Modifiability** | Rigid. Modifications or bug fixes require physical silicon redesign / re-spin. | Highly flexible. Adding or altering instructions requires updating ROM firmware microcode. |
| **Silicon Area & Cost** | Grows exponentially with instruction set complexity and number of states. | Grows linearly with microprogram length; highly structured, dense memory arrays. |
| **Control Word Length** | Not applicable (signals generated via Boolean logic). | Fixed control word length (ranges from $16$ to $128+$ bits). |
| **Decoding Latency** | Direct combinational path ($0$ additional memory cycle delays). | Memory fetch cycle required for every micro-instruction before execution. |
| **Design Complexity** | High. State assignment, logic minimization, and routing require intensive CAD optimization. | Systematic and structured. Similar to assembly software development. |
| **Error Recovery** | Impossible post-fabrication without metal layerECOs. | Possible via Writable Control Store (WCS) or microcode patch mechanisms. |

---

## 2. Hardwired Control Unit Architecture

### 2.1 Functional Block Diagram & Signal Paths

A **Hardwired Control Unit** operates as a deterministic, clocked synchronous Finite State Machine (FSM). It transforms primary inputs into output control lines purely through combinational circuits.

```mermaid
flowchart TD
    subgraph HardwiredEngine["Hardwired Control Unit Block Architecture"]
        direction TB
        CLK["Master System Clock"] --> SC["Sequence Counter<br/>(Modulo-K Binary Counter)"]
        SC --> TDEC["Step / Timing Decoder<br/>(k-to-2^k Decoder)"]
        TDEC -->|"Timing Signals (T0, T1, ... Tk-1)"| CLG["Combinational Control Logic Generator<br/>(AND-OR Matrix / PLA / PAL)"]
        
        IR["Instruction Register (IR)"] -->|"Opcode Field"| OPDEC["Opcode Decoder<br/>(m-to-2^m Decoder)"]
        OPDEC -->|"Instruction Signals (I0, I1, ... In-1)"| CLG
        
        FLAGS["Status Flags & Flip-Flops<br/>(Zero, Carry, Sign, Overflow, Interrupt)"] -->|"Condition Lines"| CLG
        EXT["External Bus Signals<br/>(Reset, Ready, Bus Request)"] -->|"External Lines"| CLG
        
        CLG -->|"Datapath Control Signals"| CP["CPU Control Points<br/>(R_in, R_out, ALU_sel, MEMR, MEMW)"]
        CLG -->|"Clear Counter (CLR)"| SC
    end
```

The hardware elements operate cooperatively as follows:
1. **Instruction Register (IR) & Opcode Decoder**:
   The $m$-bit opcode field from the IR is decoded by an $m$-to-$2^m$ decoder, producing $2^m$ mutually exclusive instruction indicator lines ($I_0, I_1, \dots, I_{2^m-1}$). Exactly one line is active ($1$) for the instruction currently undergoing execution.
2. **Sequence Counter (SC) & Timing Decoder**:
   A $k$-bit binary counter driven by the master clock cycle counts from $0$ to $2^k - 1$. Its outputs drive a $k$-to-$2^k$ decoder, generating mutually exclusive clock step pulses:

$$ T_0, T_1, T_2, \dots, T_{2^k - 1} $$

   Each timing signal $T_i$ remains active for exactly one clock period, defining the discrete time slot for executing concurrent micro-operations.
3. **Status Flags & External Inputs**:
   Conditional branch execution depends on processor status flags (Carry $C$, Zero $Z$, Negative $N$, Overflow $V$) and external control inputs (Interrupt Request $INTR$, Bus Ready $READY$).
4. **Combinational Control Logic Generator**:
   A hardwired AND-OR gate network, Programmable Logic Array (PLA), or Programmable Array Logic (PAL) synthesizes the control signals as a Boolean sum-of-products.

---

### 2.2 Mathematical Formulation of Hardwired Control Signals

Any individual control signal $c_j$ is expressed as a Boolean function of the instruction lines $I_i$, timing step pulses $T_k$, and condition flags $F_m$:

$$ \boxed{c_j = \sum_{\text{all active cases}} \Big( I_i \cdot T_k \cdot f(F_m) \Big)} $$

#### Step-by-Step Derivation of Datapath Control Signals
Consider a single-bus CPU executing three instructions: `ADD` ($I_1$), `BRANCH_ZERO` ($I_2$), and `LOAD` ($I_3$).

##### 1. Common Fetch Routine (All Instructions)
During the initial timing cycles $T_0, T_1, T_2$, every instruction executes identical fetch micro-operations:
- **Time $T_0$**: Transfer Program Counter ($PC$) to Memory Address Register ($MAR$):

$$ PC_{\text{out}} = 1, \quad MAR_{\text{in}} = 1 $$

- **Time $T_1$**: Initiate memory read, increment $PC$, wait for memory:

$$ \overline{MEMR} = 1, \quad PC_{\text{in}} = 1, \quad ALU_{\text{add4}} = 1, \quad PC_{\text{out}} = 1 $$

- **Time $T_2$**: Latch instruction word from Memory Data Register ($MDR$) into Instruction Register ($IR$):

$$ MDR_{\text{out}} = 1, \quad IR_{\text{in}} = 1 $$

##### 2. Instruction-Specific Execution Phase
- **`ADD R1, [R2]` ($I_1$)**:
  - $T_3$: $R2_{\text{out}}, MAR_{\text{in}}$ (Send operand address to memory).
  - $T_4$: $\overline{MEMR}, Y_{\text{in}}$ (Read memory operand into temporary register $Y$).
  - $T_5$: $R1_{\text{out}}, ALU_{\text{add}}, Z_{\text{in}}$ (Add $R1$ and $Y$, latch sum in temporary register $Z$).
  - $T_6$: $Z_{\text{out}}, R1_{\text{in}}, CLR_{\text{SC}}$ (Write result to $R1$, reset sequence counter to $T_0$).
- **`BRANCH_ZERO Label` ($I_2$)**:
  - $T_3$: If $Z = 1$, then $IR[\text{offset}]_{\text{out}}, ALU_{\text{add}}, PC_{\text{in}}, CLR_{\text{SC}}$; else $CLR_{\text{SC}}$ (Skip branch, reset counter).
- **`LOAD R1, [R2]` ($I_3$)**:
  - $T_3$: $R2_{\text{out}}, MAR_{\text{in}}$.
  - $T_4$: $\overline{MEMR}, MDR_{\text{in}}$.
  - $T_5$: $MDR_{\text{out}}, R1_{\text{in}}, CLR_{\text{SC}}$.

##### 3. Synthesized Boolean Equations for Hardware Control Gates
By aggregating all terms across instructions:

$$ MAR_{\text{in}} = T_0 + I_1 \cdot T_3 + I_3 \cdot T_3 = T_0 + (I_1 + I_3) \cdot T_3 $$

$$ \overline{MEMR} = T_1 + I_1 \cdot T_4 + I_3 \cdot T_4 = T_1 + (I_1 + I_3) \cdot T_4 $$

$$ PC_{\text{in}} = T_1 + I_2 \cdot T_3 \cdot Z $$

$$ CLR_{\text{SC}} = I_1 \cdot T_6 + I_2 \cdot T_3 + I_3 \cdot T_5 $$

```mermaid
flowchart TD
    subgraph LogicSynthesis["Hardware Realization of MAR_in Control Line"]
        direction TB
        T0["Timing Pulse T0"] --> OR1["OR Gate"]
        I1["Opcode Decode I1 (ADD)"] --> OR2["OR Gate"]
        I3["Opcode Decode I3 (LOAD)"] --> OR2
        OR2 --> AND1["AND Gate"]
        T3["Timing Pulse T3"] --> AND1
        AND1 --> OR1
        OR1 --> MAR_SIG["<b>MAR_in Assert Line</b><br/>Activates input latch of MAR"]
    end
```

---

### 2.3 Hardwired Design Methodologies

Hardware engineers employ three distinct classical techniques to structure hardwired control logic:

#### 1. State-Table Method (Classical Finite State Machine)
The entire processor control logic is modeled as a formal Mealy or Moore state machine.
- Each state represents a unique combination of instruction opcode and execution step.
- The control unit contains $p$ state flip-flops encoding $S \le 2^p$ distinct states ($p = \lceil \log_2 S \rceil$).
- **Next-State Logic**: A combinational decoder calculates the flip-flop excitation inputs ($D_i, J_i, K_i, T_i$) as functions of the current state and status flags.
- **Output Logic**: Control signals are generated directly from state flip-flop outputs.
- **Trade-off**: Minimizes flip-flop count, but the combinational feedback decoding tree is deep, introducing high propagation delay that limits clock frequency.

#### 2. Delay-Element Method
- Replaces counters with a cascaded chain of monostable multivibrators or lumped lumped delay lines.
- An initiating pulse enters the first delay element ($D_0$), generating $T_0$. After a calibrated time delay $\Delta \tau$, the pulse emerges from $D_1$ as $T_1$, cascading through $D_2, D_3, \dots, D_n$.
- **Trade-off**: Requires virtually zero digital decoding circuitry. However, analog delay lines are notoriously sensitive to temperature, power supply voltage drift, and silicon process variations. Consequently, this method is obsolete in modern sub-micron CMOS VLSI.

#### 3. Sequence-Counter Method (Counter-Decoder Architecture)
- Employs a single synchronous Modulo-$N$ binary counter driven by the global processor clock, paired with a $1$-of-$N$ decoder.
- The counter advances through states $0, 1, 2, \dots, N-1$ sequentially.
- When an instruction finishes, the control unit asserts the synchronous counter clear line ($CLR_{\text{SC}} = 1$), forcing the counter back to state $0$ ($T_0$) to immediately initiate the fetch cycle for the next instruction.
- **Trade-off**: Standardized, clean modular layout, highly predictable timing analysis, and minimal silicon area. This architecture is the de facto standard for commercial hardwired processors.

---

### 2.4 RISC Implementations & Hardware Trade-offs

Modern Reduced Instruction Set Computers (RISC) rely exclusively on hardwired control. The architectural synergy arises from four core RISC tenets:
1. **Fixed-Length Instructions**: Every instruction is exactly 32 bits wide, and the opcode field resides in fixed bit positions (e.g., bits $[31 \dots 26]$). Opcode decoding begins concurrently with instruction fetch, with zero variable-length parsing overhead.
2. **Single-Cycle Execution**: Micro-operations are arranged in a balanced pipeline (IF, ID, EX, MEM, WB), where each stage executes in exactly one clock cycle. Complex multi-cycle state machines are eliminated.
3. **Decoupled Load-Store Architecture**: Memory operations are strictly confined to explicit `LOAD` and `STORE` instructions. Arithmetic instructions operate solely on registers, drastically reducing the number of state transitions required.

The minimum clock period $\tau_{\text{clock}}$ of a hardwired processor is strictly bounded by the critical path of the combinational control network:

$$ \tau_{\text{clock}} \ge t_{\text{opcode\_dec}} + t_{\text{AND-OR\_logic}} + t_{\text{interconnect}} + t_{\text{setup}} $$

Because $t_{\text{AND-OR\_logic}}$ is bounded by $2\text{--}4$ gate delays ($< 100\text{ ps}$ in modern FinFET processes), hardwired control units achieve multi-gigahertz clock frequencies that microprogrammed control stores cannot match.

---

## 3. Microprogrammed Control Unit Architecture

### 3.1 Wilkes' Foundational Principle (1951)

In 1951, Professor Maurice V. Wilkes of Cambridge University observed that the design of a hardwired control unit resembled an ad-hoc, error-prone tangle of logic gates ("flying wires"). He proposed an elegant, systematic alternative: **treat control signal generation as the execution of a program stored in a specialized memory**.

Under Wilkes' paradigm:
- The execution of every machine-level instruction (macro-instruction) is implemented as a miniature program termed a **microprogram**.
- A microprogram consists of a sequence of **micro-instructions**.
- Each micro-instruction is stored as a binary word in a dedicated, high-speed memory called the **Control Store** (or **Control Memory, CM**).
- Reading a word from the Control Store directly emits the binary control signals required to drive the processor datapath for one clock cycle, along with address information specifying where the *next* micro-instruction resides.

---

### 3.2 Anatomy of the Microprogrammed Engine

```mermaid
flowchart TD
    subgraph MicroprogrammedArchitecture["Microprogrammed Control Unit Organization"]
        direction TB
        IR["Instruction Register (IR)<br/>Opcode Field"] --> MAP["Opcode Mapping Logic<br/>(PLA / Decoder / Bit Shifter)"]
        MAP -->|"Routine Base Address"| MUX["Next Address Multiplexer<br/>(Address Sequencer)"]
        
        INCR["CAR Incrementer<br/>(CAR + 1)"] -->|"Next Sequential Address"| MUX
        
        CDR_ADDR["Branch Address Field<br/>(from current Micro-instruction)"] -->|"Explicit Jump Address"| MUX
        STACK["Subroutine Return Stack<br/>(Micro-call / Micro-return)"] -->|"Return Address"| MUX
        
        MUX --> CAR["Control Address Register (CAR)<br/>Holds Control Store Address"]
        CAR --> CM["Control Memory (ROM / PROM)<br/>Stores Microprograms"]
        CM --> CDR["Control Data Register (CDR / CBR)<br/>Holds Fetched Micro-instruction"]
        
        CDR -->|"Control Signals Field"| DP["Datapath Control Points<br/>(ALU, Registers, Bus Gating)"]
        CDR -->|"Condition Select Field"| COND["Condition Multiplexer / Status Logic"]
        FLAGS["CPU Status Flags (Z, C, S, V)"] --> COND
        COND -->|"Branch Decision Line"| MUX
        CDR -->|"Branch Address Field"| CDR_ADDR
    end
```

The microprogrammed control unit comprises five indispensable hardware subsystems:

#### 1. Control Memory (CM / Control Store)
A dedicated on-chip memory array (typically high-speed ROM, PROM, or FLASH) that stores all microprograms. In machines supporting user-alterable microcode or dynamic firmware patching, a **Writable Control Store (WCS)** using fast SRAM is deployed.

#### 2. Control Address Register (CAR)
The microprogram equivalent of the CPU Program Counter ($PC$). The CAR is an $n$-bit register that holds the physical address of the micro-instruction currently being accessed from the Control Memory. If the Control Store has $W$ words, the CAR width is:

$$ \boxed{n = \lceil \log_2 W \rceil \text{ bits}} $$

#### 3. Control Data Register (CDR / CBR / Micro-instruction Register)
The microprogram equivalent of the Instruction Register ($IR$). The CDR latches the micro-instruction word fetched from the Control Memory, holding its bit fields stable throughout the execution clock cycle.

#### 4. Next-Address Generator (Microprogram Sequencer)
The microprogram sequencer determines the address loaded into the CAR for the subsequent cycle. The sequencer multiplexer arbitrates between four distinct address sources:
1. **Sequential Continuation ($CAR + 1$)**: An incrementer advances execution to the physically adjacent micro-instruction in the Control Store.
2. **Conditional / Unconditional Branch ($CDR_{\text{address}}$)**: If a selected status condition is satisfied, the branch address embedded directly in the current micro-instruction is loaded into the CAR.
3. **Opcode Mapping Logic**: When an instruction fetch routine completes, the machine instruction opcode in the $IR$ must be translated into the starting address of its corresponding execution microprogram.
4. **Subroutine Return Stack**: Supports micro-subroutines (e.g., standard effective address calculation routines shared across multiple instructions). A miniature LIFO micro-stack stores the return address ($CAR + 1$).

#### 5. Opcode Mapping Schemes
To bridge the macro-instruction opcode and the Control Store micro-routine address:
- **Direct Bit Insertion (Shift & Zero-Pad)**: An $m$-bit opcode is placed in the higher-order bits of the CAR, while lower-order bits are hardwired to zeroes:
  
$$ \text{Mapped Address} = \Big[ 0 \mathbin{\Vert} \text{Opcode} \mathbin{\Vert} 00_2 \Big] $$

  If each instruction's micro-routine is allocated up to $4$ micro-instructions, appending two zeroes ($00_2$) assigns routine base addresses at multiples of $4$ (e.g., addresses $0, 4, 8, 12, \dots$).
- **Mapping ROM / PLA**: The opcode is input to a combinational Mapping ROM or PLA that outputs the arbitrary entry address of the microprogram.

---

### 3.3 Microprogram Execution Cycle & Timing

The execution of a micro-instruction proceeds in two well-defined phases:

```mermaid
flowchart TD
    subgraph MicroCycle["Two-Phase Microprogram Clock Cycle"]
        direction TB
        subgraph Phase1["Phase 1: Micro-instruction Fetch"]
            direction TB
            P1A["CAR drives Control Store Address Lines"] --> P1B["Control Memory Access Latency (t_ROM)"]
            P1B --> P1C["CDR latches fetched Micro-instruction Word"]
        end
        subgraph Phase2["Phase 2: Micro-operation Execute & Sequencing"]
            direction TB
            P2A["Control Fields assert Datapath Signals"]
            P2B["Condition Select evaluates Status Flags"]
            P2C["Sequencer computes Next Micro-Address"]
            P2A & P2B & P2C --> P2D["CAR latches Next Address on Clock Edge"]
        end
        Phase1 --> Phase2
    end
```

#### Non-Pipelined vs Pipelined Micro-Execution
- **Non-Pipelined Micro-Engine**: Fetch and execute occur in strict serial succession within the same clock period:
  
$$ \tau_{\text{non-pipelined}} \ge t_{\text{ROM\_access}} + t_{\text{CDR\_latch}} + t_{\text{datapath\_exec}} + t_{\text{sequencer}} + t_{\text{CAR\_setup}} $$

- **Pipelined Micro-Engine (Overlapped Execution)**: While micro-instruction $k$ is driving datapath execution from the CDR, micro-instruction $k+1$ is concurrently fetched from the Control Memory into an instruction prefetch buffer. 
  - **Advantage**: Nearly doubles microprogram execution throughput.
  - **Penalty**: Conditional micro-branches that alter the CAR invalidate the prefetched micro-instruction, introducing a 1-cycle micro-branch stall bubble.

---

## 4. Horizontal vs. Vertical Micro-Instructions

The architectural formatting of the control signal field within a micro-instruction represents the central design trade-off between control word width and decoding hardware delay.

```mermaid
flowchart TD
    subgraph EncodingTaxonomy["Micro-Instruction Encoding Formats"]
        direction TB
        H["<b>Horizontal Micro-instruction</b><br/>1 Bit per Control Point<br/>Zero Decoders | Maximum Concurrency | Wide Word"]
        V["<b>Vertical Micro-instruction</b><br/>Mutually Exclusive Groups + Decoders<br/>Dense Memory | Slower Clock | Narrow Word"]
        D["<b>Diagonal / Quasi-Vertical</b><br/>Hybrid: Critical signals horizontal, non-critical vertical<br/>Balanced Commercial Compromise"]
    end
```

---

### 4.1 Horizontal Micro-Instructions

In a purely **Horizontal Micro-instruction**, no encoding is performed on the control signals. Exactly one dedicated bit is allocated for every individual control point in the CPU datapath.

```
+----+----+----+----+----+----+-------------------+--------------------+
| c1 | c2 | c3 | c4 | .. | cK | Condition Select  | Branch Address     |
+----+----+----+----+----+----+-------------------+--------------------+
|<------- K Control Bits ------>|<- log2(C+1) bits ->|<- log2(W) bits --->|
```

- If the CPU datapath contains $K$ physical control points (e.g., $K = 64$ lines), the control field occupies exactly $K = 64$ bits.
- Setting bit $c_j = 1$ asserts control line $j$ during that clock cycle; setting $c_j = 0$ leaves it inactive.

#### Architectural Properties of Horizontal Design
1. **Maximum Parallelism / Concurrency**: Any arbitrary combination of non-conflicting control signals can be asserted simultaneously within a single clock cycle.
2. **Zero Decoding Delay**: Bits from the CDR directly connect to datapath drivers without passing through intermediate decoders ($t_{\text{dec}} = 0$).
3. **Severe Memory Sparsity**: In any typical cycle, only a tiny fraction of the $K$ control lines are active (rarely more than $3\text{--}6$). The remaining bits store zeroes, wasting up to $90\text{--}95\%$ of the Control Store memory capacity.
4. **Enormous Word Length**: Word lengths frequently exceed $80\text{ to }160\text{ bits}$, requiring wide internal buses and large silicon real estate.

---

### 4.2 Vertical Micro-Instructions

A **Vertical Micro-instruction** compresses control fields by exploiting the principle of **mutual exclusivity**. 

Two control signals are *mutually exclusive* if they cannot or must not be activated at the same physical instant. Mutual exclusivity arises from two causes:
1. **Physical Resource Contention**: Two registers cannot drive the same shared single bus simultaneously (e.g., $R1_{\text{out}}$ and $R2_{\text{out}}$ would cause electrical bus contention / short circuit).
2. **Logical Incompatibility**: The ALU cannot perform addition and subtraction at the same instant ($ALU_{\text{add}}$ vs $ALU_{\text{sub}}$).

#### Group Partitioning & Decoder Sizing Principle
Let $K$ control signals be partitioned into $m$ disjoint, mutually exclusive groups:

$$ G_1, G_2, G_3, \dots, G_m $$

where group $G_i$ contains $k_i$ mutually exclusive control signals, such that $\sum_{i=1}^m k_i = K$.

Inside group $G_i$, at most *one* control signal can be active during any cycle. To activate signal $j \in G_i$, a binary pattern is placed into an encoded field of width $b_i$, which feeds a binary decoder whose outputs drive the physical control lines.

```mermaid
flowchart TD
    subgraph VerticalDecoding["Vertical Group Decoding Hardware"]
        direction TB
        CDR["Control Data Register (CDR)"] --> F1["Field 1: 3 bits"]
        CDR --> F2["Field 2: 4 bits"]
        CDR --> F3["Field 3: 2 bits"]
        
        F1 --> DEC1["3-to-8 Decoder<br/>(Outputs: 7 Signals + 1 NOP)"]
        F2 --> DEC2["4-to-16 Decoder<br/>(Outputs: 15 Signals + 1 NOP)"]
        F3 --> DEC3["2-to-4 Decoder<br/>(Outputs: 3 Signals + 1 NOP)"]
        
        DEC1 --> SIG1["Control Signals (Group 1)"]
        DEC2 --> SIG2["Control Signals (Group 2)"]
        DEC3 --> SIG3["Control Signals (Group 3)"]
    end
```

---

### 4.3 The $+1$ Rule for the Inactive (NOP) State

A fundamental mathematical requirement in vertical encoding is accounting for cycles in which **none** of the signals in a group should be active.

$$ \boxed{b_i = \left\lceil \log_2(k_i + 1) \right\rceil} $$

#### Mathematical Derivation of the $+1$ Rule
1. A group $G_i$ contains $k_i$ distinct control signals: $s_1, s_2, \dots, s_{k_i}$.
2. In any arbitrary clock cycle, the control unit must have the capability to:
   - Activate signal $s_1$, **OR**
   - Activate signal $s_2$, **OR**
   - $\dots$
   - Activate signal $s_{k_i}$, **OR**
   - Activate **NO signal** at all (Idle / No-Operation / Inactive state).
3. The total number of distinct operational states that the binary field must encode is therefore:

$$ N_{\text{states}} = k_i + 1 $$

4. An encoded binary field of width $b_i$ can represent at most $2^{b_i}$ unique states. By the pigeonhole principle:

$$ 2^{b_i} \ge k_i + 1 \implies b_i \ge \log_2(k_i + 1) \implies \boxed{b_i = \left\lceil \log_2(k_i + 1) \right\rceil} $$

Usually, the pattern $00\dots0_2$ is assigned to the NOP state, ensuring all decoder outputs remain deasserted.

!!! danger "⚠️ Critical Pen & Paper Trap: The Mandatory Active Signal Exception"
    Always check the exact wording in examination problems:
    
    1. **Default Rule (General Case)**: Unless specified otherwise, always assume that a group can be inactive during certain clock cycles. You **must** add $1$ before taking $\log_2$:
    
    $$ b = \lceil \log_2(k + 1) \rceil $$
    
    2. **Exception Case (Mandatory Active Signal)**: If the problem explicitly states: *"In every micro-instruction, exactly one signal from the group must be active"* (for instance, a 4-way multiplexer select where one input channel must always be chosen), then NO idle state exists! In this restricted case:
    
    $$ b = \lceil \log_2 k \rceil $$

---

### 4.4 Quantitative Comparison: Horizontal vs Vertical vs Diagonal

The trade-offs between horizontal, vertical, and quasi-vertical (diagonal) micro-instruction formats are summarized below:

| Dimension | Pure Horizontal | Pure Vertical | Diagonal / Quasi-Vertical |
| :--- | :--- | :--- | :--- |
| **Bit Width of Control Field** | Extremely wide ($K$ bits). | Highly compressed ($\sum \lceil \log_2(k_i + 1) \rceil$). | Intermediate ($20\text{--}50\text{ bits}$). |
| **Control Signal Decoding Delay** | **Zero** ($t_{\text{dec}} = 0$). Signals drive gates directly. | **High** ($t_{\text{dec}} = t_{\text{decoder}}$). Decoder delay in critical path. | **Low**. Fast signals unencoded; slow signals decoded. |
| **Micro-operation Concurrency** | **Maximum**. Independent control lines fired in parallel. | **Severely restricted**. At most 1 signal per group per cycle. | **Balanced**. Critical parallel paths preserved. |
| **Control Store Memory Size** | Large word length $\implies$ massive total bit capacity. | Short word length $\implies$ compact total bit capacity. | Optimized for minimal total bit area. |
| **Microprogramming Complexity** | Complex for human programmers; simple for compilers. | Intuitive; closely resembles macro-assembly code. | Standard commercial practice. |
| **Decoder Hardware Overhead** | Zero decoders required. | $m$ decoders required ($m$ groups). | Moderate decoder count. |

---

## 5. Control Store Sizing & Addressing Mathematics

### 5.1 Micro-Instruction Word Decomposition

The complete micro-instruction word latched inside the Control Data Register (CDR) consists of three primary fields:

```
+--------------------------------+-----------------------------+-------------------------------+
|      Control Signals Field     |    Condition Select Field   |   Next Micro-Address Field    |
|       (L_control bits)         |     (L_condition bits)      |       (L_address bits)        |
+--------------------------------+-----------------------------+-------------------------------+
|<----------------------------- Total Word Length L ------------------------------------------>|
```

The total word length $L$ in bits is given by:

$$ \boxed{L = L_{\text{control}} + L_{\text{condition}} + L_{\text{address}}} $$

where:

#### 1. Control Signal Field ($L_{\text{control}}$)
- **Horizontal Microcode**: Dedicated bit per signal ($K$ control signals):

$$ L_{\text{control}} = K $$

- **Vertical Microcode**: Sum of encoded fields for $m$ mutually exclusive groups:

$$ L_{\text{control}} = \sum_{i=1}^m \lceil \log_2(k_i + 1) \rceil $$

#### 2. Branch / Condition Select Field ($L_{\text{condition}}$)
Evaluates CPU status flags (e.g., Unconditional, Zero $Z$, Carry $C$, Negative $N$, Overflow $V$). If there are $C$ status conditions plus one unconditional branch state:

$$ L_{\text{condition}} = \lceil \log_2(C + 1) \rceil \quad \text{or} \quad \lceil \log_2 C \rceil $$

#### 3. Next Micro-Address Field ($L_{\text{address}}$)
Directly encodes the jump target micro-address in the Control Store. For a Control Store containing $W$ words, addressing every unique location requires:

$$ \boxed{L_{\text{address}} = \lceil \log_2 W \rceil \text{ bits}} $$

---

### 5.2 Control Store Capacity Sizing Formulas

The total capacity of the Control Store (microprogram memory) is calculated as:

$$ \text{Capacity}_{\text{bits}} = W \times L \quad \text{bits} $$

$$ \text{Capacity}_{\text{Bytes}} = \frac{W \times L}{8} \quad \text{Bytes} $$

#### Determining Word Capacity ($W$) from Machine Specifications
In processor design problems, the total microprogram word capacity $W$ is derived from the instruction set specification:
- Let $N$ be the number of machine instructions supported by the ISA.
- Let $M_{\text{avg}}$ be the average number of micro-instructions required for the execution routine of each instruction.
- Let $F$ be the number of common micro-instructions dedicated to common CPU overhead routines (Instruction Fetch routine, Decode routine, Interrupt Service vector routine).

The total number of micro-instructions $W$ residing in the Control Store is:

$$ \boxed{W = (N \times M_{\text{avg}}) + F} $$

The physical address bus width of the microprogram sequencer is then $\lceil \log_2 W \rceil$.

---

## 6. Nano-programming Architecture

### 6.1 The Two-Level Control Memory Hierarchy

In large CISC architectures (such as the classic **Motorola 68000**), pure horizontal microprogramming provides desirable execution speed and zero decoder delays, but the control store becomes prohibitively massive. 

Upon analyzing horizontal microcode, computer architects discovered a striking redundancy:
- A processor may require $W = 2048$ micro-instructions across its various routines.
- Each horizontal word may require $L_{\text{horizontal}} = 128$ control bits.
- Single-level store size: $2048 \times 128 = 262,144\text{ bits}$.
- However, across all $2048$ cycles, many micro-instructions generate **identical control vectors** (e.g., standard register transfers, ALU add cycles, memory wait loops). The number of **unique** control signal patterns $H$ is typically a small fraction of $W$ (e.g., $H = 256$ unique patterns out of $2048$).

To eliminate this massive redundancy, **Nano-programming** introduces a **two-level control memory hierarchy**:

```mermaid
flowchart TD
    subgraph NanoArchitecture["Two-Level Nano-programming Engine"]
        direction TB
        CAR["Control Address Register (CAR)<br/>Width: log2(W) bits"] --> CM["Level 1: Control Memory (CM)<br/>W Words x log2(H) Bits<br/>(Stores Pointers into Nano-Store)"]
        CM --> CDR["Control Data Register (CDR)<br/>Holds Nano-Store Address Pointer"]
        
        CDR --> nCAR["Nano-Control Address Register (nCAR)<br/>Width: log2(H) bits"]
        nCAR --> nCM["Level 2: Nano-Control Memory (nCM)<br/>H Words x L_horizontal Bits<br/>(Stores Unique Horizontal Control Words)"]
        nCM --> nCDR["Nano-Control Data Register (nCDR)<br/>Holds Wide Horizontal Control Word"]
        
        nCDR --> DP["Datapath Control Points (Unencoded)"]
    end
```

The hierarchy operates in two decoupled tiers:

#### Tier 1: Level 1 Control Memory (Microprogram Memory / Pointer Store)
- Retains the full program sequencing flow ($W$ words).
- Does **not** store control signals. Each word stores a short **pointer** (address) pointing to one of the $H$ unique words in the Nano-Control Memory.
- Word length: $\lceil \log_2 H \rceil$ bits.
- Total Level 1 Capacity:

$$ S_1 = W \times \lceil \log_2 H \rceil \quad \text{bits} $$

#### Tier 2: Level 2 Nano-Control Memory (Nano-Store / nCM)
- Stores only the $H$ unique, unencoded horizontal control words ($H \ll W$).
- Word length: $L_{\text{horizontal}}$ bits.
- Total Level 2 Capacity:

$$ S_2 = H \times L_{\text{horizontal}} \quad \text{bits} $$

---

### 6.2 Mathematical Derivation of Memory Capacity Savings

#### 1. Baseline Capacity (Single-Level Horizontal Store)
A conventional single-level horizontal control store requires:

$$ S_{\text{standard}} = W \times L_{\text{horizontal}} \quad \text{bits} $$

#### 2. Nano-programmed Two-Level Capacity
The aggregate capacity of both memory tiers in a nano-programmed system is:

$$ \boxed{S_{\text{nano}} = S_1 + S_2 = \Big( W \times \lceil \log_2 H \rceil \Big) + \Big( H \times L_{\text{horizontal}} \Big) \quad \text{bits}} $$

#### 3. Absolute Memory Bit Savings ($\Delta S$)
The net silicon storage bits saved by nano-programming is:

$$ \Delta S = S_{\text{standard}} - S_{\text{nano}} = W \cdot L_{\text{horizontal}} - W \lceil \log_2 H \rceil - H \cdot L_{\text{horizontal}} $$

$$ \Delta S = (W - H) \cdot L_{\text{horizontal}} - W \lceil \log_2 H \rceil $$

#### 4. Fractional Memory Saving Ratio ($\rho$)
Dividing by the standard single-level capacity yields the fractional savings:

$$ \rho = 1 - \frac{S_{\text{nano}}}{S_{\text{standard}}} = 1 - \frac{W \lceil \log_2 H \rceil + H \cdot L_{\text{horizontal}}}{W \cdot L_{\text{horizontal}}} $$

$$ \boxed{\rho = 1 - \left( \frac{\lceil \log_2 H \rceil}{L_{\text{horizontal}}} + \frac{H}{W} \right)} $$

$$ \text{Percentage Savings} = \rho \times 100\% $$

#### 5. Breakeven Analysis
Nano-programming achieves positive memory reduction ($\Delta S > 0$) if and only if:

$$ \frac{\lceil \log_2 H \rceil}{L_{\text{horizontal}}} + \frac{H}{W} < 1 $$

In practical CISC microprocessors where $L_{\text{horizontal}} \ge 100$, $W \ge 2048$, and $H \le 256$:
- $\frac{\lceil \log_2 256 \rceil}{128} = \frac{8}{128} = 0.0625$ ($6.25\%$).
- $\frac{H}{W} = \frac{256}{2048} = 0.125$ ($12.5\%$).
- Aggregate ratio $= 0.0625 + 0.125 = 0.1875$.
- **Net Memory Savings**: $1 - 0.1875 = 0.8125 = \mathbf{81.25\%}$ reduction in control store silicon footprint!

!!! warning "⚠️ The Latency Penalty of Nano-programming"
    While nano-programming achieves staggering memory area savings, it introduces a **two-level memory access latency penalty**:
    
    $$ \tau_{\text{nano\_cycle}} \approx t_{\text{CM\_access}} + t_{\text{nCM\_access}} $$
    
    Because the Level 2 Nano-Store cannot be addressed until the Level 1 Control Memory pointer is fetched and latched, the effective control cycle time is roughly doubled compared to a single-level store.

---

## 7. Pen-and-Paper Execution Guides & Mental Shortcuts

### 7.1 Algorithmic Procedure: Vertical Field Bit Allocation

When presented with a collection of mutually exclusive control signal groups, execute this deterministic 4-step sequence:

```
[Step 1: Check Inactive State] ──> Does each group allow an idle / NOP state?
                                   ├── YES: Add +1 to group size (k_i + 1)
                                   └── NO (Explicitly forbidden): Use group size (k_i)
                                   
[Step 2: Compute Field Bits]  ──> b_i = ceil( log2( Effective Size ) )

[Step 3: Sum Control Fields]  ──> L_control = sum( b_i )

[Step 4: Append Other Fields] ──> L_total = L_control + ceil( log2( C + 1 ) ) + ceil( log2( W ) )
```

---

### 7.2 The GATE Control Unit Mental Shortcuts

!!! tip "💡 Mental Shortcut 1: Address Field Power of 2 Quick-Check"
    For a control store with $W$ words:
    - If $W$ is an exact power of $2$ ($W = 2^p$), the address field is strictly $p$ bits.
    - If $W$ lies strictly between two powers of $2$ ($2^{p-1} < W \le 2^p$), the address field is strictly $p$ bits.
    
    *Example*: For $W = 1000$ words, $2^9 = 512 < 1000 \le 1024 = 2^{10} \implies \lceil \log_2 1000 \rceil = 10\text{ bits}$.

!!! tip "💡 Mental Shortcut 2: Nano-Store Pointer Bit Sizing"
    A frequent examination mistake is using the total word count $W$ to size the Level 1 data width.
    - Level 1 **Word Count** $= W$.
    - Level 1 **Word Length** $= \lceil \log_2 H \rceil$ (governed by unique nano-words $H$, NOT $W$!).
    - Level 2 **Word Count** $= H$.
    - Level 2 **Word Length** $= L_{\text{horizontal}}$ (governed by datapath control points).

---

## 8. Common Pitfalls & Anti-Patterns

### Pitfall 1: Omitting the $+1$ NOP State in Vertical Encodings
- **The Mistake**: Encoding a group of $7$ mutually exclusive signals as $\lceil \log_2 7 \rceil = 3$ bits without providing an inactive pattern.
- **The Consequence**: A 3-bit binary code has $8$ states ($000_2 \dots 111_2$). If $7$ states are assigned to the $7$ signals and none is reserved for NOP, one signal from the group will be permanently forced active every single clock cycle!
- **The Correction**: Allocate $\lceil \log_2(7 + 1) \rceil = \lceil \log_2 8 \rceil = 3$ bits. Here $3$ bits suffices because $7+1=8$, but for $8$ signals, omitting $+1$ yields $\lceil \log_2 8 \rceil = 3$ bits (wrong!), whereas correct sizing requires $\lceil \log_2(8 + 1) \rceil = 4$ bits.

### Pitfall 2: Confusing the CAR with the CDR
- **The Mistake**: Treating the Control Address Register (CAR) as the register that drives datapath control points.
- **The Consequence**: Conflating addressing with control. The CAR holds an internal memory address ($n$ bits). The Control Data Register (CDR) holds the retrieved micro-instruction ($L$ bits) that drives the CPU datapath and sequencer.

### Pitfall 3: Neglecting Branch & Condition Fields in Word Sizing
- **The Mistake**: Computing total micro-instruction length $L$ solely as the sum of control signal bits ($L = L_{\text{control}}$).
- **The Consequence**: Underestimating Control Store size. A functional micro-instruction must specify its successor address ($L_{\text{address}} = \lceil \log_2 W \rceil$) and branch condition selection ($L_{\text{condition}} = \lceil \log_2 C \rceil$).

### Pitfall 4: Assuming Hardwired Control Units Store Microcode
- **The Mistake**: Asserting that a RISC processor with hardwired control executes microprograms.
- **The Consequence**: Fundamental conceptual error. Hardwired units possess **no** control memory, **no** micro-instructions, and **no** micro-sequencer. Control signals are produced on-the-fly via combinational logic gates.

---

## 9. Comprehensive Step-by-Step Worked GATE PYQs

### Problem 1: Vertical Micro-instruction Bit Optimization (GATE 2024–2026 Archetype)

???+ example "GATE CS Archetype: Complete Vertical Micro-instruction Format Sizing"
    **Question**:
    A processor datapath contains $68$ control signals partitioned into five mutually exclusive groups:
    - Group $A$: $14$ signals.
    - Group $B$: $7$ signals.
    - Group $C$: $21$ signals.
    - Group $D$: $11$ signals.
    - Group $E$: $15$ signals.
    
    Each group requires an inactive (no-operation) state.
    
    In addition, the micro-instruction supports:
    - $12$ status condition flags for conditional branching, plus $1$ unconditional branch state.
    - A Control Store capacity of $2048$ words.
    
    Calculate:
    1. The number of bits required for the control signal fields ($L_{\text{control}}$).
    2. The number of bits required for the branch condition select field ($L_{\text{condition}}$).
    3. The number of bits required for the branch address field ($L_{\text{address}}$).
    4. The total micro-instruction word length $L$.
    5. The total size of the Control Store in Bytes.
    6. The number of bits saved in the control field compared to a purely horizontal design.

    **Step-by-Step Solution**:
    
    **1. Sizing the Vertical Control Fields ($L_{\text{control}}$)**:
    Since each group requires an inactive state, we apply the $+1$ rule:
    
    $$
    \begin{array}{llll}
    \text{Group } A: & k_A = 14 \implies b_A = \lceil \log_2(14 + 1) \rceil = \lceil \log_2 15 \rceil = \mathbf{4 \text{ bits}} & (2^4 = 16 \ge 15) \\
    \text{Group } B: & k_B = 7 \implies b_B = \lceil \log_2(7 + 1) \rceil = \lceil \log_2 8 \rceil = \mathbf{3 \text{ bits}} & (2^3 = 8 \ge 8) \\
    \text{Group } C: & k_C = 21 \implies b_C = \lceil \log_2(21 + 1) \rceil = \lceil \log_2 22 \rceil = \mathbf{5 \text{ bits}} & (2^5 = 32 \ge 22) \\
    \text{Group } D: & k_D = 11 \implies b_D = \lceil \log_2(11 + 1) \rceil = \lceil \log_2 12 \rceil = \mathbf{4 \text{ bits}} & (2^4 = 16 \ge 12) \\
    \text{Group } E: & k_E = 15 \implies b_E = \lceil \log_2(15 + 1) \rceil = \lceil \log_2 16 \rceil = \mathbf{4 \text{ bits}} & (2^4 = 16 \ge 16)
    \end{array}
    $$
    
    Total control field width:
    
    $$ L_{\text{control}} = b_A + b_B + b_C + b_D + b_E = 4 + 3 + 5 + 4 + 4 = \mathbf{20 \text{ bits}} $$
    
    **2. Sizing the Condition Select Field ($L_{\text{condition}}$)**:
    The system supports $12$ condition flags plus $1$ unconditional branch state, giving $12 + 1 = 13$ mutually exclusive branching choices:
    
    $$ L_{\text{condition}} = \lceil \log_2 13 \rceil = \mathbf{4 \text{ bits}} \quad (2^4 = 16 \ge 13) $$
    
    **3. Sizing the Next Micro-Address Field ($L_{\text{address}}$)**:
    The Control Store has $W = 2048$ words:
    
    $$ L_{\text{address}} = \lceil \log_2 2048 \rceil = \log_2(2^{11}) = \mathbf{11 \text{ bits}} $$
    
    **4. Total Micro-instruction Word Length ($L$)**:
    
    $$ L = L_{\text{control}} + L_{\text{condition}} + L_{\text{address}} = 20 + 4 + 11 = \mathbf{35 \text{ bits}} $$
    
    **5. Total Control Store Size in Bytes**:
    
    $$ \text{Capacity}_{\text{bits}} = 2048 \times 35 = 71,680 \text{ bits} $$
    
    $$ \text{Capacity}_{\text{Bytes}} = \frac{71,680 \text{ bits}}{8 \text{ bits/Byte}} = \mathbf{8,960 \text{ Bytes}} = \mathbf{8.75 \text{ KB}} $$
    
    **6. Bits Saved in Control Field**:
    In a pure horizontal format, $68$ individual control signals require $68$ bits:
    
    $$ \text{Bits Saved} = 68 - 20 = \mathbf{48 \text{ bits per word}} \quad \left( \frac{48}{68} \times 100\% = 70.59\% \text{ reduction} \right) $$

---

### Problem 2: Control Store Capacity Sizing from Machine ISA Specifications

???+ example "GATE CS Archetype: Complete Control Memory Sizing for a CISC CPU"
    **Question**:
    A CISC processor has an instruction set architecture comprising $96$ distinct instructions. 
    - The execution of each instruction requires an average of $14$ micro-instructions.
    - In addition, the microprogram requires $24$ common micro-instructions to execute the Instruction Fetch routine, Decode routine, and Interrupt Acknowledgment cycle.
    - The CPU datapath utilizes $54$ control signals. The micro-instruction format is horizontal for control signals.
    - The sequencer uses $8$ status branch conditions (including unconditional jump).
    
    Calculate:
    1. The total number of micro-instructions ($W$) in the Control Store.
    2. The width of the Next-Address field in the micro-instruction.
    3. The total micro-instruction word length $L$.
    4. The total capacity of the Control Store in bits and in Kilobytes.

    **Step-by-Step Solution**:
    
    **1. Total Number of Micro-instructions ($W$)**:
    
    $$ W = (N \times M_{\text{avg}}) + F = (96 \times 14) + 24 = 1344 + 24 = \mathbf{1368 \text{ words}} $$
    
    **2. Width of Next-Address Field ($L_{\text{address}}$)**:
    To address $1368$ unique memory locations:
    
    $$ 2^{10} = 1024 < 1368 \le 2048 = 2^{11} \implies L_{\text{address}} = \lceil \log_2 1368 \rceil = \mathbf{11 \text{ bits}} $$
    
    **3. Total Word Length ($L$)**:
    - Control field (Horizontal): $L_{\text{control}} = 54\text{ bits}$.
    - Condition field: $8$ conditions $\implies L_{\text{condition}} = \lceil \log_2 8 \rceil = 3\text{ bits}$.
    - Next-address field: $L_{\text{address}} = 11\text{ bits}$.
    
    $$ L = 54 + 3 + 11 = \mathbf{68 \text{ bits}} $$
    
    **4. Total Control Store Capacity**:
    
    $$ \text{Capacity}_{\text{bits}} = W \times L = 1368 \times 68 = \mathbf{93,024 \text{ bits}} $$
    
    $$ \text{Capacity}_{\text{Bytes}} = \frac{93,024}{8} = 11,628 \text{ Bytes} \approx \mathbf{11.36 \text{ KB}} $$

---

### Problem 3: Nano-programming Memory Capacity Reduction (Motorola 68000 Archetype)

???+ example "GATE CS Archetype: Nano-Store Memory Reduction Ratio"
    **Question**:
    A microprogrammed computer has a control store of $W = 4096$ words. The processor datapath generates $L_{\text{horizontal}} = 120$ horizontal control signals.
    
    An architectural audit reveals that across the entire microprogram, there are only $H = 128$ unique combinations of control signals.
    
    The architecture is redesigned using a two-level nano-programming scheme.
    
    Calculate:
    1. The storage capacity in bits for the conventional single-level horizontal Control Store.
    2. The word length and bit capacity of the Level 1 Control Memory (CM).
    3. The word length and bit capacity of the Level 2 Nano-Control Memory (nCM).
    4. The total bit capacity of the nano-programmed system.
    5. The percentage memory reduction achieved by nano-programming.

    **Step-by-Step Solution**:
    
    **1. Conventional Single-Level Control Store Capacity**:
    
    $$ S_{\text{standard}} = W \times L_{\text{horizontal}} = 4096 \times 120 = \mathbf{491,520 \text{ bits}} $$
    
    **2. Level 1 Control Memory (CM) Sizing**:
    - Level 1 stores $W = 4096$ words.
    - Each word stores a pointer to one of $H = 128$ unique nano-instructions.
    - Pointer width:

    $$ \text{Pointer Bits} = \lceil \log_2 H \rceil = \log_2 128 = \mathbf{7 \text{ bits}} $$

    - Level 1 Capacity:

    $$ S_1 = W \times \lceil \log_2 H \rceil = 4096 \times 7 = \mathbf{28,672 \text{ bits}} $$
    
    **3. Level 2 Nano-Control Memory (nCM) Sizing**:
    - Level 2 stores $H = 128$ unique words.
    - Each word is a full horizontal control word of width $L_{\text{horizontal}} = 120\text{ bits}$.
    - Level 2 Capacity:

    $$ S_2 = H \times L_{\text{horizontal}} = 128 \times 120 = \mathbf{15,360 \text{ bits}} $$
    
    **4. Total Nano-programmed Bit Capacity**:
    
    $$ S_{\text{nano}} = S_1 + S_2 = 28,672 + 15,360 = \mathbf{44,032 \text{ bits}} $$
    
    **5. Percentage Memory Reduction**:
    
    $$ \Delta S = S_{\text{standard}} - S_{\text{nano}} = 491,520 - 44,032 = 447,488 \text{ bits saved} $$
    
    $$ \text{Percentage Savings} = \frac{447,488}{491,520} \times 100\% = \left( 1 - \frac{44,032}{491,520} \right) \times 100\% = \mathbf{91.04\%} $$
    
    *Verification using theoretical formula*:
    
    $$ \rho = 1 - \left( \frac{\lceil \log_2 H \rceil}{L} + \frac{H}{W} \right) = 1 - \left( \frac{7}{120} + \frac{128}{4096} \right) = 1 - (0.05833 + 0.03125) = 1 - 0.08958 = \mathbf{91.04\%} $$

---

### Problem 4: Hardwired Control Unit Sequence Counter & Logic Synthesis

???+ example "GATE CS Archetype: Derivation of Minimal Control Logic"
    **Question**:
    A hardwired CPU possesses a 3-bit sequence counter ($SC$) producing timing signals $T_0$ through $T_7$. The processor executes three instructions:
    - $I_0$ (`MOV R1, R2`): $R2_{\text{out}}, R1_{\text{in}}$ at $T_3$; $CLR_{\text{SC}}$ at $T_4$.
    - $I_1$ (`ADD R1, R2`): $R2_{\text{out}}, Y_{\text{in}}$ at $T_3$; $R1_{\text{out}}, ALU_{\text{add}}, Z_{\text{in}}$ at $T_4$; $Z_{\text{out}}, R1_{\text{in}}, CLR_{\text{SC}}$ at $T_5$.
    - $I_2$ (`JNZ Label`): If $Z = 0$, $IR[\text{addr}]_{\text{out}}, PC_{\text{in}}, CLR_{\text{SC}}$ at $T_3$; If $Z = 1$, $CLR_{\text{SC}}$ at $T_3$.
    
    Common fetch operations occur at:
    - $T_0$: $PC_{\text{out}}, MAR_{\text{in}}$.
    - $T_1$: $\overline{MEMR}, PC_{\text{in}}, ALU_{\text{inc}}, PC_{\text{out}}$.
    - $T_2$: $MDR_{\text{out}}, IR_{\text{in}}$.
    
    Derive the minimal Boolean sum-of-products expressions for:
    1. $PC_{\text{out}}$
    2. $R2_{\text{out}}$
    3. $CLR_{\text{SC}}$

    **Step-by-Step Solution**:
    
    We inspect the activation schedule for each required signal across all instructions and timing pulses:
    
    **1. Boolean Function for $PC_{\text{out}}$**:
    - $PC_{\text{out}}$ is asserted during:
      - $T_0$ (Fetch step 1: send PC to MAR).
      - $T_1$ (Fetch step 2: send PC to ALU incrementer).
    
    $$ \boxed{PC_{\text{out}} = T_0 + T_1} $$
    
    **2. Boolean Function for $R2_{\text{out}}$**:
    - $R2_{\text{out}}$ is asserted during:
      - $I_0$ at $T_3$ (`MOV` source register read).
      - $I_1$ at $T_3$ (`ADD` second operand transfer to temporary register $Y$).
    
    $$ R2_{\text{out}} = I_0 \cdot T_3 + I_1 \cdot T_3 = \boxed{(I_0 + I_1) \cdot T_3} $$
    
    **3. Boolean Function for $CLR_{\text{SC}}$ (Clear Sequence Counter)**:
    - For $I_0$, completion occurs at $T_4 \implies I_0 \cdot T_4$.
    - For $I_1$, completion occurs at $T_5 \implies I_1 \cdot T_5$.
    - For $I_2$, completion occurs at $T_3$ regardless of whether branch is taken or not ($Z=0$ or $Z=1$):

    $$ I_2 \cdot T_3 \cdot \overline{Z} + I_2 \cdot T_3 \cdot Z = I_2 \cdot T_3 \cdot (\overline{Z} + Z) = I_2 \cdot T_3 $$
    
    Aggregating all completion terms:
    
    $$ \boxed{CLR_{\text{SC}} = I_0 \cdot T_4 + I_1 \cdot T_5 + I_2 \cdot T_3} $$

---

### Problem 5: Complex Sequencer Mapping Logic & Opcode Bit Extraction

???+ example "GATE 2025/2026 Archetype: Mapping Logic Bit Placement"
    **Question**:
    A computer has an 8-bit opcode field in its instruction register. The microprogrammed control store contains $4096$ words.
    
    To implement fast mapping from opcode to micro-routine base address, the architecture designer connects the 8-bit opcode to the Control Address Register (CAR) with hardwired bits.
    
    Each instruction's micro-routine requires a maximum of $8$ consecutive micro-instructions. The lowest $64$ words of the Control Store (addresses $0 \dots 63$) are reserved for system reset, fetch, and interrupt vector routines.
    
    Determine:
    1. The total bit width of the CAR.
    2. The minimum number of lower-order zero bits that must be appended to the opcode to allocate $8$ words per micro-routine.
    3. The bit mapping of the CAR $[b_{11} \dots b_0]$ given that the mapping must start above address $64$.

    **Step-by-Step Solution**:
    
    **1. CAR Width**:
    The Control Store has $W = 4096$ words:
    
    $$ \text{CAR Width} = \log_2(4096) = \log_2(2^{12}) = \mathbf{12 \text{ bits}} \quad (b_{11} b_{10} \dots b_1 b_0) $$
    
    **2. Lower-Order Spacing Bits**:
    Each instruction's microprogram requires up to $8$ micro-instructions. To space consecutive routine base addresses $8$ locations apart:
    
    $$ 8 = 2^3 \implies \mathbf{3 \text{ lower-order zero bits}} \quad (b_2 b_1 b_0 = 000_2) $$
    
    Multiplying by $2^3$ steps addresses by increments of $8$ ($0, 8, 16, 24, \dots$).
    
    **3. Reserved Offset and Bit Allocation**:
    - The lowest $64$ addresses ($0 \dots 63$) are reserved.
    - $64 = 2^6$. An address $\ge 64$ requires at least one bit among $b_{11} \dots b_6$ to be asserted, or a fixed offset added.
    - The opcode requires $8$ bits.
    - Available bit slots in CAR: $12$ bits total.
    - We have $3$ lower bits fixed to $0$ ($b_2, b_1, b_0$).
    - This leaves $12 - 3 = 9$ higher-order bits: $b_{11} \dots b_3$.
    - Placing the 8-bit opcode in $b_{10} \dots b_3$ and setting $b_{11} = 0$ or setting $b_6 = 1$:
      Notice that if we set $b_6 = 1$ (which adds $64$), the base address becomes:

    $$ \text{Address} = 64 + (\text{Opcode} \times 8) $$

      In pure bit-wiring without an adder, we can allocate bit $b_{11} = 0$, place the 8-bit opcode into bits $[b_{10} \dots b_3]$, and ensure the reserved block occupies a disjoint region, or set bit $b_6$ as an offset line.
      If $b_{11} = 0, b_{10} \dots b_3 = \text{Opcode}$, then since opcode $00000000_2$ would map to address $0$, to preserve the first $64$ words for system routines, the designer sets bit $b_{11} = 1$ (placing all instruction microprograms in the upper half of ROM, starting at address $2048 > 64$), or maps opcodes $[0 \dots 255]$ with base address:

    $$ \text{CAR} = \Big[ 0 \mathbin{\Vert} \text{Opcode}[7..0] \mathbin{\Vert} 000_2 \Big] \quad \text{with opcode space shifted by } 8 \ge 64/8. $$

---

## 10. Summary & High-Yield Quick Reference

<div style="overflow-x: auto; overflow-y: hidden;">

| Concept / Metric | Hardwired Control Unit | Microprogrammed Control Unit | Nano-programmed Control Unit |
| :--- | :--- | :--- | :--- |
| **Primary Building Block** | Logic Gates, Flip-Flops, Decoders. | Control ROM, CAR, CDR, Sequencer. | Level 1 Pointer ROM + Level 2 Nano-Store ROM. |
| **Cycle Latency** | Single gate propagation ($< 1\text{ ns}$). | One ROM access cycle ($t_{\text{ROM}}$). | Two sequential ROM access cycles ($t_{\text{CM}} + t_{\text{nCM}}$). |
| **Modification Cost** | Silicon re-spin (Impossible in field). | Microcode / Firmware update. | Nano-store Firmware update. |
| **Control Signal Concurrency** | High (determined by combinational paths). | Max in Horizontal; Low in Vertical. | High (stores wide horizontal words). |
| **Word Length Sizing** | Not applicable. | $L_{\text{control}} + L_{\text{cond}} + \lceil \log_2 W \rceil$. | L1: $\lceil \log_2 H \rceil$; L2: $L_{\text{horizontal}}$. |
| **Memory Bit Formula** | Zero memory bits. | $W \times L$ bits. | $W \lceil \log_2 H \rceil + H \cdot L_{\text{horizontal}}$ bits. |
| **Typical Target Architecture** | High-performance RISC (ARM, RISC-V). | General CISC (x86, IBM System/360). | Silicon-constrained CISC (Motorola 68000). |

</div>
