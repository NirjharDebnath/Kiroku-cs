# 01. Instruction Set Architecture & Addressing Modes

The **Instruction Set Architecture (ISA)** is the foundational contract between hardware and software. It defines the abstract machine interface visible to the compiler writer and assembly programmer—encompassing the processor's native data types, register set, memory addressing models, and machine instruction formats—without exposing the underlying microarchitectural implementation (such as pipelining, execution units, or cache hierarchy).

A comprehensive understanding of ISA principles, instruction encoding trade-offs, byte endianness, and addressing modes is fundamental to computer engineering and forms a recurring core of the GATE Computer Science syllabus.

---

## 1. Machine Architectures by Address Format

Instruction formats are classified by the number of explicit operand addresses embedded within the instruction word. The number of explicit addresses dictates the instruction length, the total program length (instruction count), compiler complexity, and the internal data path organization of the processor.

<div style="width: 100%; overflow-x: auto; white-space: nowrap; padding-bottom: 8px;">
$\text{Instruction Cycle: } [\text{Fetch: } IR \leftarrow M[PC], \; PC \leftarrow PC + 4] \longrightarrow [\text{Decode Opcode \& Read Regs}] \longrightarrow [\text{Compute EA: } EA \leftarrow [R] + D] \longrightarrow [\text{Memory Read: } MDR \leftarrow M[EA]] \longrightarrow [\text{ALU Execute \& Writeback}]$
</div>

### 1.1 The Four Classical Machine Classes

```mermaid
flowchart TD
    subgraph MachineTaxonomy["Instruction Set Classification by Address Count"]
        direction TB
        M3["<b>3-Address Architecture</b><br/>OP Dest, Src1, Src2<br/>General Register Organization (RISC)"]
        M2["<b>2-Address Architecture</b><br/>OP Dest/Src1, Src2<br/>Destructive Overwrite (x86 CISC)"]
        M1["<b>1-Address Architecture</b><br/>OP Operand<br/>Implicit Accumulator Register ($AC$)"]
        M0["<b>0-Address Architecture</b><br/>OP<br/>Implicit Stack Evaluation ($TOS$, $NOS$)"]
    end
```

#### 1. Three-Address Machine (General Register Organization)
Every instruction specifies two source operands and one distinct destination operand:

$$ \text{Instruction Format:} \quad [\text{Opcode}] \; [R_{\text{dest}}] \; [R_{\text{src1}}] \; [R_{\text{src2}}] $$

- **Semantics**: $R_{\text{dest}} \leftarrow [R_{\text{src1}}] \mathbin{\text{op}} [R_{\text{src2}}]$.
- **Characteristics**: Operands are preserved; source registers are not overwritten. Programs have the lowest dynamic instruction count, but individual instruction words are wide because three separate register or address specifiers must be encoded.
- **Representative Architectures**: Modern RISC architectures (MIPS, ARM, RISC-V).

#### 2. Two-Address Machine (Destructive Register Organization)
One operand field serves as both a source and the final destination:

$$ \text{Instruction Format:} \quad [\text{Opcode}] \; [R_{\text{dest/src1}}] \; [R_{\text{src2}}] $$

- **Semantics**: $R_{\text{dest}} \leftarrow [R_{\text{dest}}] \mathbin{\text{op}} [R_{\text{src2}}]$.
- **Characteristics**: The original value of $R_{\text{dest}}$ is destructively overwritten. If the original value is needed later, the compiler must insert a preceding `MOV` instruction. Instruction words are narrower than in 3-address machines, balancing code density with register flexibility.
- **Representative Architectures**: Intel x86, Motorola 68000.

#### 3. One-Address Machine (Accumulator Architecture)
The CPU contains a single dedicated arithmetic register called the **Accumulator ($AC$)**. All operations implicitly take one operand from $AC$ and write the result back into $AC$:

$$ \text{Instruction Format:} \quad [\text{Opcode}] \; [\text{Address } M] $$

- **Semantics**: $AC \leftarrow AC \mathbin{\text{op}} \text{Memory}[M]$.
- **Characteristics**: Instructions require only one explicit address field, making instruction words very compact. However, dynamic instruction count rises dramatically, and memory traffic is high because partial results must constantly be loaded into and stored out of the accumulator.
- **Representative Architectures**: Early mainframes (IBM 7090), classic microprocessors (PDP-8, MOS 6502).

#### 4. Zero-Address Machine (Stack Architecture)
All arithmetic and logical instructions operate on implicit operands residing at the top of an evaluation stack. No explicit register or memory operand addresses are specified in arithmetic instructions:

$$ \text{Instruction Format:} \quad [\text{Opcode}] $$

- **Semantics**: Operands are popped from the Top of Stack ($TOS$) and Next on Stack ($NOS$), the operation is evaluated, and the result is pushed back onto $TOS$:

$$ \text{Pop } B; \quad \text{Pop } A; \quad \text{Push } (A \mathbin{\text{op}} B) $$

- **Characteristics**: Expressions must be converted to **Postfix Notation (Reverse Polish Notation, RPN)** prior to code generation. Explicit address fields appear only in memory transfer instructions (`PUSH [Addr]` and `POP [Addr]`). Instruction words are extremely short (often 8 bits).
- **Representative Architectures**: Burroughs B5500, Java Virtual Machine (JVM bytecode), WebAssembly (Wasm).

---

### 1.2 Side-by-Side Expression Evaluation Benchmark

To rigorously compare the operational mechanics, program length, and memory bus traffic of all four machine types, we evaluate the arithmetic expression:

$$ X = (A + B) \times (C + D) $$

Assume:
- Memory operands $A, B, C, D, X$ reside at distinct main memory addresses.
- Memory addresses require $16$ bits ($2$ bytes).
- Register addresses require $4$ bits (for $16$ general-purpose registers, $R_0 \dots R_{15}$).
- Basic opcodes require $8$ bits ($1$ byte).
- Memory data word size is $16$ bits ($2$ bytes).

#### Assembly Programs & Instruction Formats

| Step | 3-Address Machine | 2-Address Machine | 1-Address Machine (Accumulator) | 0-Address Machine (Stack) |
| :---: | :--- | :--- | :--- | :--- |
| 1 | `LOAD R1, A` | `LOAD R1, A` | `LOAD A` | `PUSH A` |
| 2 | `LOAD R2, B` | `ADD R1, B` | `ADD B` | `PUSH B` |
| 3 | `ADD R1, R1, R2` | `LOAD R2, C` | `STORE T` | `ADD` |
| 4 | `LOAD R2, C` | `ADD R2, D` | `LOAD C` | `PUSH C` |
| 5 | `LOAD R3, D` | `MUL R1, R2` | `ADD D` | `PUSH D` |
| 6 | `ADD R2, R2, R3` | `STORE X, R1` | `MUL T` | `ADD` |
| 7 | `MUL R1, R1, R2` | — | `STORE X` | `MUL` |
| 8 | `STORE X, R1` | — | — | `POP X` |

???+ example "Step-by-Step Pen & Paper Execution Trace: Stack Evaluation ($TOS$ State Transition)"
    Evaluation of $X = (A + B) \times (C + D)$ on a 0-address stack architecture. Postfix form: $A \; B + C \; D + \times$.

    $$
    \begin{array}{lll}
    \text{1. Initial State:} & \text{Evaluation stack is empty} & \text{Stack: } [\emptyset] \\
    \text{2. } \texttt{PUSH A} & \text{Read } \text{Memory}[A] \text{ and push onto stack} & \text{Stack: } [A] \\
    \text{3. } \texttt{PUSH B} & \text{Read } \text{Memory}[B] \text{ and push onto stack} & \text{Stack: } [B, A] \quad (TOS = B) \\
    \text{4. } \texttt{ADD} & \text{Pop } B, A; \; \text{Push } (A + B) & \text{Stack: } [A + B] \\
    \text{5. } \texttt{PUSH C} & \text{Read } \text{Memory}[C] \text{ and push onto stack} & \text{Stack: } [C, A + B] \\
    \text{6. } \texttt{PUSH D} & \text{Read } \text{Memory}[D] \text{ and push onto stack} & \text{Stack: } [D, C, A + B] \\
    \text{7. } \texttt{ADD} & \text{Pop } D, C; \; \text{Push } (C + D) & \text{Stack: } [C + D, A + B] \\
    \text{8. } \texttt{MUL} & \text{Pop } (C + D), (A + B); \; \text{Push } (A + B) \times (C + D) & \text{Stack: } [(A + B) \times (C + D)] \\
    \text{9. } \texttt{POP X} & \text{Pop } TOS \text{ and write result to } \text{Memory}[X] & \text{Stack: } [\emptyset] \quad (\mathbf{Execution \; Complete!})
    \end{array}
    $$

---

### 1.3 Quantitative Comparison Matrix

<div style="overflow-x: auto; overflow-y: hidden;">

$$
\begin{array}{|l|c|c|c|c|}
\hline
\textbf{Metric} & \textbf{3-Address} & \textbf{2-Address} & \textbf{1-Address (AC)} & \textbf{0-Address (Stack)} \\
\hline
\text{Total Instructions} & 8 & 6 & 7 & 8 \\
\text{Memory Read Operations (Data)} & 4 \; (A, B, C, D) & 4 \; (A, B, C, D) & 5 \; (A, B, C, D, T) & 4 \; (A, B, C, D) \\
\text{Memory Write Operations (Data)} & 1 \; (X) & 1 \; (X) & 2 \; (T, X) & 1 \; (X) \\
\text{Temporary Storage Needed} & \text{Registers } (R_1, R_2, R_3) & \text{Registers } (R_1, R_2) & \text{Memory Temp } (T) & \text{Internal Stack } (TOS) \\
\text{Expression Evaluation Form} & \text{Infix parse tree} & \text{Infix DAG} & \text{Sequential accumulator} & \text{Postfix (RPN)} \\
\hline
\end{array}
$$

</div>

!!! tip "💡 Pro Tip: Evaluating Complex Expressions on Stack Machines"
    For a 0-address machine, always construct the **Postfix (Reverse Polish Notation)** string first:
    
    $$ X = \frac{A + B \times C}{D - E \times F} \implies A \; B \; C \times + \; D \; E \; F \times - \; / $$
    
    Each variable maps directly to a `PUSH` instruction, and each operator maps to a stack ALU operation. For $n$ operands and $m$ binary operators, the program strictly requires $n$ `PUSH` instructions, $m$ arithmetic instructions, and $1$ `POP` instruction to store the final result.

---

### 1.4 Architectural Trade-offs Summary

| Parameter | 3-Address | 2-Address | 1-Address (Accumulator) | 0-Address (Stack) |
| :--- | :--- | :--- | :--- | :--- |
| **Code Density** | Low (wide words) | Medium | High (short words) | Highest for arithmetic opcodes |
| **Instruction Count** | Lowest | Moderate | High | Highest |
| **Memory Traffic** | Minimal (registers cache operands) | Low to Medium | High (frequent spilling to RAM) | Moderate (spills if stack overflows cache) |
| **Compiler Complexity** | High (graph coloring register allocation) | Medium | Low | Lowest (trivial syntax tree traversal) |
| **Hardware Pipelining** | Ideal (independent register fields) | Good | Poor (bottleneck on $AC$) | Difficult (strict serialization at $TOS$) |

---

## 2. Instruction Word Encoding & The Expanding Opcode Algorithm

In computer design, instruction memory bandwidth is a critical constraint. Designers must pack variable numbers of operands into a **fixed-length instruction word** (e.g., 16 bits or 32 bits). The **Expanding Opcode** technique dynamically adjusts the bit-width of the opcode field: instructions requiring fewer operands allocate the unneeded operand bits to expand the opcode field, thereby accommodating a larger repertoire of operations.

```mermaid
flowchart TD
    subgraph WordPartitioning["Fixed 16-Bit Instruction Word Expansion"]
        direction TB
        F2["<b>2-Address Format</b><br/>Opcode: 4 bits [15..12]<br/>Addr1: 6 bits [11..6] | Addr2: 6 bits [5..0]"]
        F1["<b>1-Address Format</b><br/>Expanded Opcode: 10 bits [15..6]<br/>Addr1: 6 bits [5..0]"]
        F0["<b>0-Address Format</b><br/>Fully Expanded Opcode: 16 bits [15..0]<br/>No Address Fields"]
        F2 -->|"Unused 4-bit Opcode Patterns Reclaimed"| F1
        F1 -->|"Unused 10-bit Opcode Patterns Reclaimed"| F0
    end
```

### 2.1 The Prefix-Free Property & Kraft-McMillan Inequality

An expanding opcode scheme must be **uniquely decodable without lookahead**. When the CPU instruction decoder inspects the leading bits of an instruction, it must determine the instruction format without ambiguity. Therefore, the set of opcodes forms a **prefix code** (no valid opcode can be a proper prefix of any other opcode).

#### Theorem (Kraft-McMillan Inequality for Expanding Opcodes)
Let $S = \{I_1, I_2, \dots, I_m\}$ be a set of instructions encoded in an alphabet of radix $r = 2$ with opcode bit-lengths $l_1, l_2, \dots, l_m$. A prefix-free opcode assignment exists if and only if:

<div style="overflow-x: auto; overflow-y: hidden;">

$$ \sum_{i=1}^{m} 2^{-l_i} \le 1 $$

</div>

Equality holds if and only if the encoding is **complete (exhaustive)**, meaning no bit pattern is wasted.

---

### 2.2 The Conservation of Bit Patterns Law

Consider an $N$-bit fixed instruction word with operand address fields of size $A$ bits each.

1. **Stage 1 (2-Address Instructions)**:
   - Opcode width: $l_2 = N - 2A$ bits.
   - Total theoretical bit patterns: $2^{N - 2A}$.
   - If the architecture instantiates $m$ distinct 2-address instructions, the number of **unallocated patterns** is:

$$ U_2 = 2^{N - 2A} - m $$

2. **Stage 2 (1-Address Instructions)**:
   - Each unallocated 2-address pattern is extended by reclaiming one $A$-bit address field, yielding an expanded opcode width of $l_1 = (N - 2A) + A = N - A$ bits.
   - Total 1-address patterns made available:

$$ \text{Capacity}_1 = U_2 \times 2^A = (2^{N - 2A} - m) \times 2^A $$

   - If the architecture instantiates $p$ distinct 1-address instructions, the remaining unallocated patterns are:

$$ U_1 = \text{Capacity}_1 - p = (2^{N - 2A} - m) \times 2^A - p $$

3. **Stage 3 (0-Address Instructions)**:
   - Reclaiming the second $A$-bit address field yields a fully expanded opcode of width $l_0 = N$ bits.
   - Total 0-address patterns available:

$$ \text{Capacity}_0 = U_1 \times 2^A = \Big[ (2^{N - 2A} - m) \times 2^A - p \Big] \times 2^A $$

Multiplying out the expression yields the universal **Master Conservation Equation**:

$$ \boxed{m \cdot 2^{2A} + p \cdot 2^A + q \le 2^N} $$

where:
- $m$ is the number of 2-address instructions.
- $p$ is the number of 1-address instructions.
- $q$ is the number of 0-address instructions.
- $2^N$ is the total combinatorial state space of the $N$-bit instruction word.

---

### 2.3 Concrete Walkthrough: 16-Bit Word with 6-Bit Addresses

Let instruction length $N = 16$ bits, and each memory/register address field $A = 6$ bits ($2^6 = 64$ addressable registers).

$$ \text{Opcode bits for 2-address instruction} = 16 - (2 \times 6) = 4 \text{ bits} $$

Total possible 4-bit patterns $= 2^4 = 16$.

Suppose the designer mandates:
- $m = 14$ two-address instructions.
- We wish to determine the maximum number of 1-address and 0-address instructions possible.

```
Pattern Range: [0000] to [1111]
  0000 : 2-Address Instruction 1
  0001 : 2-Address Instruction 2
  ...
  1101 : 2-Address Instruction 14
  ----------------------------------------------- Unused 4-bit Patterns:
  1110 : Unused (Expands to 1-address space)
  1111 : Unused (Expands to 1-address space)
```

1. **Unallocated 2-address patterns**:

$$ U_2 = 16 - 14 = 2 \text{ patterns } (1110_2 \text{ and } 1111_2) $$

2. **Available 1-address patterns**:
   Reclaiming the first 6-bit operand field produces opcodes of length $4 + 6 = 10$ bits:

$$ \text{Capacity}_1 = 2 \times 2^6 = 2 \times 64 = 128 \text{ instructions} $$

3. **Allocating 1-address instructions**:
   Suppose the architecture instantiates $p = 120$ one-address instructions.
   Remaining unallocated patterns:

$$ U_1 = 128 - 120 = 8 \text{ patterns} $$

4. **Available 0-address instructions**:
   Reclaiming the final 6-bit field produces opcodes of length $10 + 6 = 16$ bits:

$$ q = 8 \times 2^6 = 8 \times 64 = \mathbf{512 \text{ instructions}} $$

#### Kraft's Inequality Verification
Substitute $m = 14$ ($l = 4$), $p = 120$ ($l = 10$), and $q = 512$ ($l = 16$):

$$ \sum 2^{-l_i} = 14 \times 2^{-4} + 120 \times 2^{-10} + 512 \times 2^{-16} $$

$$ \frac{14}{16} + \frac{120}{1024} + \frac{512}{65536} = \frac{57344 + 7680 + 512}{65536} = \frac{65536}{65536} = 1.000000 \quad (\mathbf{Exact!}) $$

The encoding is completely exhaustive, with zero wasted bit patterns.

---

## 3. Endianness: Byte-Ordering Architecture

Modern microprocessors are **byte-addressable**: every physical memory location stores exactly one byte ($8$ bits) and possesses a unique address. When multi-byte data types (e.g., 16-bit halfwords, 32-bit integers, 64-bit floating-point numbers) are stored in memory, their constituent bytes must be placed into consecutive byte locations. The spatial assignment convention is known as **Endianness**.

```mermaid
flowchart TD
    subgraph ByteDefinitions["32-Bit Scalar: 0x1A2B3C4D"]
        direction TB
        B3["Byte 3 (MSB): 0x1A"]
        B2["Byte 2: 0x2B"]
        B1["Byte 1: 0x3C"]
        B0["Byte 0 (LSB): 0x4D"]
    end
    subgraph MemLayout["Physical Memory Mapping at Base Address 0x100"]
        direction TB
        BE["<b>Big-Endian</b><br/>0x100: 0x1A (MSB)<br/>0x101: 0x2B<br/>0x102: 0x3C<br/>0x103: 0x4D (LSB)"]
        LE["<b>Little-Endian</b><br/>0x100: 0x4D (LSB)<br/>0x101: 0x3C<br/>0x102: 0x2B<br/>0x103: 0x1A (MSB)"]
    end
    ByteDefinitions --> BE
    ByteDefinitions --> LE
```

### 3.1 Formal Definitions

- **Big-Endian ("Big End First")**:
  The **Most Significant Byte (MSB)** of the data word is placed at the **lowest physical memory address** (the base address $A$). Succeeding bytes decrease in significance as addresses increase:

$$ \text{Address}(k) = \text{Base} + (n - 1 - k) $$

  *Dominant Systems*: Internet Protocols (TCP/IP network byte order), IBM z/Architecture, classic Sun SPARC, Motorola 68000.

- **Little-Endian ("Little End First")**:
  The **Least Significant Byte (LSB)** of the data word is placed at the **lowest physical memory address** (the base address $A$). Succeeding bytes increase in significance as addresses increase:

$$ \text{Address}(k) = \text{Base} + k $$

  *Dominant Systems*: Intel x86/x64, AMD64, ARM (default mode), RISC-V.

---

### 3.2 Memory Storage Trace: Value `0x1A2B3C4D`

Consider a 32-bit unsigned integer $V = \text{0x1A2B3C4D}_{16}$ stored at base address $\text{0x100}$:

<div style="overflow-x: auto; overflow-y: hidden;">

$$
\begin{array}{|c|c|c|c|}
\hline
\textbf{Byte Address} & \textbf{Bit Slice} & \textbf{Big-Endian Content} & \textbf{Little-Endian Content} \\
\hline
\text{0x100} & \text{Bits } [31 \dots 24] \text{ or } [7 \dots 0] & \mathbf{0x1A} \; (\text{MSB}) & \mathbf{0x4D} \; (\text{LSB}) \\
\text{0x101} & \text{Bits } [23 \dots 16] & 0x2B & 0x3C \\
\text{0x102} & \text{Bits } [15 \dots 8]  & 0x3C & 0x2B \\
\text{0x103} & \text{Bits } [7 \dots 0] \text{ or } [31 \dots 24] & \mathbf{0x4D} \; (\text{LSB}) & \mathbf{0x1A} \; (\text{MSB}) \\
\hline
\end{array}
$$

</div>

!!! note "📌 Word Alignment Requirements"
    Most ISAs enforce or encourage natural alignment for multi-byte loads and stores:
    
    $$ \text{Physical Address} \equiv 0 \pmod{\text{Data Size in Bytes}} $$
    
    A 4-byte integer must begin at an address divisible by 4 (e.g., `0x100`, `0x104`). An unaligned access (e.g., loading 4 bytes from `0x102`) forces the memory controller to execute two consecutive memory cycles and stitch the fragments together, degrading throughput or triggering an alignment trap.

---

### 3.3 The String vs. Integer Disparity

A frequent trap in competitive examinations is the interaction between character arrays (strings) and multi-byte integers:

- **Character arrays** in C (`char str[] = "GATE"`) are sequences of 1-byte elements. By definition of the C language standard, array indices strictly map to ascending memory addresses:

$$ \&\text{str}[0] = 0x200 \implies \text{'G'} \; (0x47) $$

$$ \&\text{str}[1] = 0x201 \implies \text{'A'} \; (0x41) $$

$$ \&\text{str}[2] = 0x202 \implies \text{'T'} \; (0x54) $$

$$ \&\text{str}[3] = 0x203 \implies \text{'E'} \; (0x45) $$

**Endianness has zero impact on the physical layout of 1-byte arrays.** `str[0]` is stored at `0x200` on both Big-Endian and Little-Endian machines.

However, if an integer pointer is cast to re-read that memory as a multi-byte word:

```c
char str[] = "GATE";
uint32_t val = *(uint32_t *)str;
```

- **On a Big-Endian Machine**: Byte at `0x200` is the MSB:

$$ \text{val} = (\text{'G'} \ll 24) | (\text{'A'} \ll 16) | (\text{'T'} \ll 8) | \text{'E'} = \mathbf{0x47415445} $$

- **On a Little-Endian Machine**: Byte at `0x200` is the LSB:

$$ \text{val} = (\text{'E'} \ll 24) | (\text{'T'} \ll 16) | (\text{'A'} \ll 8) | \text{'G'} = \mathbf{0x45544147} $$

---

### 3.4 C Pointer Type-Punning & Architectural Detection

A software routine can empirically detect the host CPU endianness at runtime by casting a multi-byte integer to a byte pointer:

```c
#include <stdio.h>
#include <stdint.h>

int is_little_endian(void) {
    uint16_t test_word = 0x0001;
    uint8_t *byte_ptr = (uint8_t *)&test_word;
    return (*byte_ptr == 0x01); // Returns 1 on Little-Endian, 0 on Big-Endian
}
```

```
Memory representation of test_word (0x0001):
  Little-Endian: [Addr + 0]: 0x01 (LSB), [Addr + 1]: 0x00 (MSB) -> *byte_ptr == 0x01
  Big-Endian:    [Addr + 0]: 0x00 (MSB), [Addr + 1]: 0x01 (LSB) -> *byte_ptr == 0x00
```

---

## 4. Complete Taxonomy of Addressing Modes

The **Addressing Mode** specifies the mathematical rule by which the control unit calculates the **Effective Address ($EA$)** of an operand during instruction execution.

Modern architectures implement distinct addressing modes to optimize specific programming language constructs, including constant literals, scalar variables, pointers, 1D/2D arrays, dynamically allocated structures, and position-independent branch targets.

```mermaid
flowchart TD
    subgraph EAPipeline["CPU Effective Address Generation Unit"]
        direction TB
        REG["Register File<br/>$R$, $IX$, $BR$, $PC$"]
        INST["Instruction Register ($IR$)<br/>Address / Offset Field $A$"]
        ALU_EA["Address Adder / ALU"]
        REG --> ALU_EA
        INST --> ALU_EA
        ALU_EA --> EA_OUT["Effective Address ($EA$)"]
        EA_OUT --> MEM_SYS["Memory System / Cache"]
    end
```

---

### 4.1 In-Depth Analysis of the 10 Canonical Modes

#### 1. Immediate Addressing Mode
The operand is directly embedded within the instruction word itself. No memory address is computed.

- **Assembly Notation**: `MOV R1, #500` or `ADDI R1, R2, 42`
- **Effective Address**: N/A (Operand is inside the Instruction Register $IR$).
- **Memory References**:
  - Instruction Fetch: $1$ memory cycle (to read the instruction).
  - Operand Fetch: $0$ memory cycles.
  - **Total**: $1$ memory access.
- **Primary Use-Case**: Initializing constants, loop counter boundaries, immediate offsets.
- **Limitation**: The magnitude of the constant is bounded by the width of the instruction's immediate field.

#### 2. Register Direct Addressing Mode
The operand resides in a named CPU general-purpose register. The instruction word specifies only the register identifier.

- **Assembly Notation**: `ADD R1, R2`
- **Effective Address**: N/A (Operand is inside Register $R$).
- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $0$ memory cycles (high-speed internal register file access).
  - **Total**: $1$ memory access.
- **Primary Use-Case**: Intermediate variables in arithmetic computations, compiler register allocation.
- **Advantage**: Fastest possible operand access; requires only $\lceil \log_2(\text{Registers}) \rceil$ bits to encode.

#### 3. Direct (Absolute) Addressing Mode
The instruction word contains the complete physical or virtual memory address of the operand.

- **Assembly Notation**: `LOAD R1, [1000]`
- **Effective Address**:

$$ EA = A $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $1$ memory cycle (reading $\text{Memory}[A]$).
  - **Total**: $2$ memory accesses.
- **Primary Use-Case**: Accessing global static variables whose memory addresses are fixed at link time.
- **Disadvantage**: Limited address space if the address field $A$ is smaller than the full address bus.

#### 4. Register Indirect Addressing Mode
The instruction specifies a general-purpose register that holds the effective memory address of the operand.

- **Assembly Notation**: `LOAD R1, [R2]` or `MOV R1, (R2)`
- **Effective Address**:

$$ EA = [R] $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $1$ memory cycle (reading $\text{Memory}[[R]]$).
  - **Total**: $2$ memory accesses.
- **Primary Use-Case**: De-referencing pointers in C (`*ptr`), stepping through linked lists, passing parameters by reference.

#### 5. Memory Indirect Addressing Mode
The address field $A$ points to a memory location that itself contains the effective address of the operand.

- **Assembly Notation**: `LOAD R1, @1000` or `LOAD R1, [[1000]]`
- **Effective Address**:

$$ EA = \text{Memory}[A] $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Pointer Fetch: $1$ memory cycle (reading intermediate address from $\text{Memory}[A]$).
  - Operand Fetch: $1$ memory cycle (reading operand from $\text{Memory}[EA]$).
  - **Total**: $3$ memory accesses.
- **Primary Use-Case**: Implementing pointer-to-pointer dereferencing (`**ptr`), jump tables, dynamic linkers.
- **Disadvantage**: High memory latency penalty due to cascaded memory references.

#### 6. Indexed Addressing Mode
The effective address is computed by adding the contents of an **Index Register ($IX$)** to an address constant or offset ($A$) embedded in the instruction.

- **Assembly Notation**: `LOAD R1, 200[IX]`
- **Effective Address**:

$$ EA = [IX] + A $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $1$ memory cycle.
  - **Total**: $2$ memory accesses.
- **Primary Use-Case**: Array indexing where the base address of the array is fixed in $A$ and the array index is dynamically incremented in $IX$:

$$ \&A[i] = \text{Base}(A) + i \times \text{SizeOfElement} $$

#### 7. Base-Register Addressing Mode
The effective address is computed by adding the contents of a dedicated or general **Base Register ($BR$)** to a displacement offset ($D$) embedded in the instruction.

- **Assembly Notation**: `LOAD R1, 16(BR)`
- **Effective Address**:

$$ EA = [BR] + D $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $1$ memory cycle.
  - **Total**: $2$ memory accesses.
- **Primary Use-Case**:
  - Relocatable code execution: The operating system loads a program into arbitrary physical RAM segments by simply initializing $BR$ with the segment base address.
  - Struct field access: $BR$ points to the start of a `struct`, while $D$ is the compile-time offset to an individual member field.

!!! tip "💡 Conceptual Contrast: Indexed vs. Base-Register Addressing"
    While both compute an effective address via addition ($[R] + \text{Offset}$):
    - In **Indexed Mode**, the address field $A$ typically holds the **large base address** (fixed), while the register holds the **small variable index** (changing in loops).
    - In **Base-Register Mode**, the register holds the **large base address** (segment origin), while the instruction field $D$ holds a **small displacement**.

#### 8. Program Counter (PC) Relative Addressing Mode
The effective address is obtained by adding a signed displacement offset ($D$) to the current contents of the **Program Counter ($PC$)**.

- **Assembly Notation**: `BEQ R1, R2, +24`
- **Effective Address**:

$$ EA = [PC]_{\text{updated}} + D $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Target Branch Execution: $0$ data memory cycles (modifies $PC$ directly).
  - **Total**: $1$ memory access.
- **Primary Use-Case**: Position-Independent Code (PIC) for conditional branches and short jumps (`if-else`, loops). The code can be relocated anywhere in memory without patching branch target addresses.

#### 9. Auto-Increment Addressing Mode
The operand's effective address is the current content of the register. After the memory access is initiated, the register is automatically incremented by the step size $d$ (where $d$ equals the byte-width of the accessed data type).

- **Assembly Notation**: `LOAD R1, (R2)+`
- **Micro-Operations**:

$$ EA = [R]; \quad R \leftarrow [R] + d $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $1$ memory cycle.
  - **Total**: $2$ memory accesses.
- **Primary Use-Case**: Sequential table/array processing, implementing stack `POP` operations ($TOS$ incremented after read).

#### 10. Auto-Decrement Addressing Mode
The register is decremented by the step size $d$ *before* its contents are utilized as the effective memory address.

- **Assembly Notation**: `LOAD R1, -(R2)`
- **Micro-Operations**:

$$ R \leftarrow [R] - d; \quad EA = [R] $$

- **Memory References**:
  - Instruction Fetch: $1$ memory cycle.
  - Operand Fetch: $1$ memory cycle.
  - **Total**: $2$ memory accesses.
- **Primary Use-Case**: Processing arrays in reverse order, implementing stack `PUSH` operations (stack pointer decremented before write in descending stacks).

---

### 4.2 Master Comparison & Memory Access Reference Matrix

Assume a 1-word instruction format and a 1-word scalar data operand:

<div style="overflow-x: auto; overflow-y: hidden;">

$$
\begin{array}{|l|l|l|l|c|l|}
\hline
\textbf{Addressing Mode} & \textbf{Assembly Syntax} & \textbf{Effective Address } (EA) & \textbf{Operand Location} & \textbf{Memory Accesses} & \textbf{Canonical Compiler Use-Case} \\
\hline
\text{Immediate} & \text{MOV R1, \#100} & \text{N/A} & \text{Instruction Register } (IR) & 1 + 0 = \mathbf{1} & \text{Constant literals, loop counters} \\
\text{Register Direct} & \text{ADD R1, R2} & \text{N/A} & \text{Register } R_2 & 1 + 0 = \mathbf{1} & \text{High-speed local variables} \\
\text{Direct / Absolute} & \text{LOAD R1, [1000]} & EA = A & \text{Memory }[A] & 1 + 1 = \mathbf{2} & \text{Global / static variables} \\
\text{Register Indirect} & \text{LOAD R1, [R2]} & EA = [R2] & \text{Memory }[[R2]] & 1 + 1 = \mathbf{2} & \text{Pointer dereference } (*p) \\
\text{Memory Indirect} & \text{LOAD R1, @1000} & EA = \text{Mem}[A] & \text{Memory }[\text{Mem}[A]] & 1 + 2 = \mathbf{3} & \text{Pointer-to-pointer } (**pp) \\
\text{Indexed} & \text{LOAD R1, A[IX]} & EA = [IX] + A & \text{Memory }[[IX] + A] & 1 + 1 = \mathbf{2} & \text{Array element access } A[i] \\
\text{Base-Register} & \text{LOAD R1, D(BR)} & EA = [BR] + D & \text{Memory }[[BR] + D] & 1 + 1 = \mathbf{2} & \text{Record / Struct field, Relocation} \\
\text{PC-Relative} & \text{JMP Label} & EA = [PC] + D & \text{Memory }[[PC] + D] & 1 + 0 = \mathbf{1} & \text{Position-independent branches} \\
\text{Auto-Increment} & \text{LOAD R1, (R2)+} & EA = [R2]; \; R2 \mathrel{+}= d & \text{Memory }[[R2]] & 1 + 1 = \mathbf{2} & \text{Array iteration, Stack POP} \\
\text{Auto-Decrement} & \text{LOAD R1, -(R2)} & R2 \mathrel{-}= d; \; EA = [R2] & \text{Memory }[[R2]] & 1 + 1 = \mathbf{2} & \text{Reverse iteration, Stack PUSH} \\
\hline
\end{array}
$$

</div>

---

## 5. Pen-and-Paper Execution Guides & Mental Shortcuts

### 5.1 The Expanding Opcode Conservation Grid

When authoring solutions to expanding opcode problems under examination conditions, never solve by ad-hoc trial-and-error. Always populate a **Conservation Table**:

#### Step-by-Step Procedure
1. Identify the total instruction width $N$ and the width of each address field $A_1, A_2, \dots$.
2. Compute the theoretical maximum capacity of the highest-order instruction class:

$$ C_{\max} = 2^{N - \sum A_i} $$

3. Subtract the actual number of instantiated instructions ($m$) to find the free prefix patterns:

$$ \text{Free Patterns} = C_{\max} - m $$

4. Multiply the free patterns by $2^{\text{Freed Bits}}$ to obtain the exact capacity of the next lower instruction class.
5. Repeat iteratively down to 0-address instructions.

```
+---------------------------------------------------------------------------------------+
| STAGE              | OPCODE BITS   | TOTAL SLOTS     | USED SLOTS | FREE TO EXPAND    |
+---------------------------------------------------------------------------------------+
| 2-Address (m used) | N - 2A        | 2^(N - 2A)      | m          | U2 = 2^(N-2A) - m |
| 1-Address (p used) | N - A         | U2 * 2^A        | p          | U1 = (U2*2^A) - p |
| 0-Address (q max)  | N             | U1 * 2^A        | q = U1*2^A | 0 (Exhaustive)    |
+---------------------------------------------------------------------------------------+
```

---

### 5.2 The PC-Relative Branch Calculation Rule

A chronic pitfall in computer architecture exams is forgetting that by the time a branch instruction's displacement is added to the Program Counter, **the $PC$ has already been incremented** past the current instruction!

$$ \boxed{\text{Target Address} = [PC]_{\text{updated}} + \text{Displacement}} $$

$$ \boxed{\text{Displacement} = \text{Target Address} - [PC]_{\text{updated}}} $$

where:

$$ [PC]_{\text{updated}} = \text{Address of Branch Instruction} + \text{Length of Branch Instruction} $$

```
Branch Instruction at Address: 0x1000  (Instruction Length = 4 bytes)
  1. Fetch Phase: PC immediately advances to 0x1004.
  2. Decode Phase: Target Address = 0x1080.
  3. Displacement = 0x1080 - 0x1004 = +0x7C (+124 bytes).
  (DO NOT calculate 0x1080 - 0x1000 = 0x80; that is incorrect!)
```

!!! warning "⚠️ Beware: Byte-Addressed vs. Word-Addressed PC Displacements"
    In RISC architectures (such as MIPS or ARM Thumb-2):
    - Instructions are strictly 32-bit ($4$ bytes) aligned.
    - The lowest two bits of any instruction address are always `00`.
    - Hardware branch instructions omit the lowest 2 bits from the immediate field, storing the offset as a **signed word count**:
    
    $$ \text{Displacement}_{\text{bytes}} = \text{Offset Field Value} \times 4 $$
    
    Always check whether the problem specifies the offset in bytes or in instructions/words!

---

## 6. Comprehensive Worked GATE CS Problems

???+ example "GATE CS Archetype: Opcode Expansion Boundary Limits (Classic & GATE 2021)"
    **Question**: A computer system has a 16-bit instruction word length. The architecture supports $64$ general-purpose CPU registers. Instructions can have two register operands, one register operand, or zero operands. If there are already $12$ two-address instructions and $180$ zero-address instructions defined, what is the maximum number of one-address instructions that can be supported?

    **Step-by-Step Mathematical Derivation**:

    1. **Parameter Identification**:
        - Instruction length $N = 16$ bits.
        - Number of registers $R = 64 \implies \text{Register address field } A = \log_2(64) = 6 \text{ bits}$.
        - Number of 2-address instructions $m = 12$.
        - Number of 0-address instructions $q = 180$.
        - Unknown: Maximum number of 1-address instructions $p_{\max}$.

    2. **2-Address Instruction Slot Capacity**:
        - Two register fields require $2 \times 6 = 12$ bits.
        - Opcode width $= 16 - 12 = 4$ bits.
        - Total possible 4-bit patterns $= 2^4 = 16$.
        - Unallocated 4-bit patterns:

    $$ U_2 = 16 - 12 = 4 \text{ patterns} $$

    3. **1-Address and 0-Address Expansion Equations**:
        - Each unallocated 2-address pattern expands into $2^6 = 64$ one-address slots.
        - Let $p$ be the number of instantiated 1-address instructions.
        - The number of unallocated 1-address patterns is:

    $$ U_1 = (4 \times 64) - p = 256 - p $$

        - Each unallocated 1-address pattern expands into $2^6 = 64$ zero-address slots:

    $$ \text{Total 0-Address Slots } q = U_1 \times 64 = (256 - p) \times 64 $$

    4. **Solving for Maximum $p$**:
        We are given that $q = 180$ zero-address instructions must be accommodated.
        Because $U_1$ must be an integer:

    $$ U_1 \times 64 \ge 180 \implies U_1 \ge \left\lceil \frac{180}{64} \right\rceil = \lceil 2.8125 \rceil = 3 $$

        At least $3$ unallocated 1-address patterns must be surrendered to generate the required $180$ zero-address patterns (which will produce $3 \times 64 = 192$ available slots, satisfying $192 \ge 180$).

    5. **Maximizing $p$**:

    $$ U_1 = 256 - p \ge 3 \implies p \le 256 - 3 = \mathbf{253} $$

    **Verification via Master Conservation Formula**:

    $$ m \cdot 2^{2A} + p \cdot 2^A + q \le 2^N $$

    $$ 12 \cdot 2^{12} + 253 \cdot 2^6 + 180 \le 2^{16} $$

    $$ 12(4096) + 253(64) + 180 = 49152 + 16192 + 180 = 65524 \le 65536 \quad (\mathbf{Valid!}) $$

    If $p = 254$:

    $$ 12(4096) + 254(64) + 180 = 49152 + 16256 + 180 = 65588 > 65536 \quad (\text{Exceeds bit limit!}) $$

    **Final Answer**: The maximum number of 1-address instructions is **253**.

---

???+ example "GATE 2023 CS: PC-Relative Branch Offset with Word Addressing"
    **Question**: An instruction `BR_COND L` is stored at memory byte address `0x2000` in a 32-bit byte-addressable processor. The branch target label `L` is located at byte address `0x2180`. All instructions in this architecture are 32 bits wide. In the machine instruction encoding, the relative offset is represented as a signed integer specifying the number of *words* (not bytes) relative to the updated Program Counter ($PC$). What is the decimal value encoded in the offset field of the instruction?

    **Step-by-Step Analysis**:

    1. **Identify Instruction Boundary**:
        - Current instruction address $= \text{0x2000}_{16} = 8192_{10}$.
        - Instruction width $= 32 \text{ bits} = 4 \text{ bytes}$.
        - Target address $L = \text{0x2180}_{16} = (2 \times 4096) + (1 \times 256) + (8 \times 16) = 8192 + 256 + 128 = 8576_{10}$.

    2. **Compute Updated Program Counter ($PC$)**:
        During the instruction fetch stage, the $PC$ is incremented by 4 bytes:

    $$ [PC]_{\text{updated}} = \text{0x2000} + 4 = \text{0x2004}_{16} = 8196_{10} $$

    3. **Compute Byte Displacement**:

    $$ \Delta_{\text{bytes}} = \text{Target Address} - [PC]_{\text{updated}} = \text{0x2180} - \text{0x2004} = \text{0x017C}_{16} $$

        In decimal:

    $$ \Delta_{\text{bytes}} = 8576 - 8196 = +380 \text{ bytes} $$

    4. **Convert Byte Offset to Word Offset**:
        Since the architecture specifies the offset in 4-byte words:

    $$ \text{Offset Field Value} = \frac{\Delta_{\text{bytes}}}{4} = \frac{380}{4} = \mathbf{+95} $$

    **Final Answer**: The offset field contains the value **95** (or `0x005F`).

---

???+ example "GATE 2020 CS: Endianness & Pointer Type-Punning"
    **Question**: Consider the following C program executed on a 32-bit Little-Endian architecture where `sizeof(int) = 4` and `sizeof(short) = 2`:

    ```c
    #include <stdio.h>

    int main() {
        int arr[2] = {0x12345678, 0x9ABCDEF0};
        short *s_ptr = (short *)arr;
        printf("%X", *(s_ptr + 2));
        return 0;
    }
    ```

    What hexadecimal output is printed by the program?

    **Step-by-Step Memory Trace**:

    1. **Analyze Array Layout in Little-Endian Memory**:
        Let base address of `arr` be `0x1000`.

        - Element `arr[0] = 0x12345678`:
            - LSB `0x78` stored at `0x1000`
            - Byte `0x56` stored at `0x1001`
            - Byte `0x34` stored at `0x1002`
            - MSB `0x12` stored at `0x1003`

        - Element `arr[1] = 0x9ABCDEF0`:
            - LSB `0xF0` stored at `0x1004`
            - Byte `0xDE` stored at `0x1005`
            - Byte `0xBC` stored at `0x1006`
            - MSB `0x9A` stored at `0x1007`

    2. **Pointer Arithmetic on `short*`**:
        - `s_ptr` has type `short*`, so each pointer increment advances by `sizeof(short) = 2` bytes.
        - `s_ptr + 0` points to address `0x1000`.
        - `s_ptr + 1` points to address `0x1000 + 2 = 0x1002`.
        - `s_ptr + 2` points to address `0x1000 + 4 = \text{0x1004}`.

    3. **Dereferencing `*(s_ptr + 2)` as a 16-bit Short**:
        The 2 bytes at `0x1004` and `0x1005` are read into a 16-bit short:
        - Address `0x1004` holds `0xF0` (LSB of the short).
        - Address `0x1005` holds `0xDE` (MSB of the short).

        On Little-Endian hardware, reconstituting the 16-bit integer gives:

    $$ \text{Value} = (\text{Byte at 0x1005} \ll 8) \; | \; (\text{Byte at 0x1004}) = (\text{0xDE} \ll 8) \; | \; \text{0xF0} = \mathbf{\text{0xDEF0}} $$

    **Final Answer**: Output is **DEF0** (or signed representation `-8464` depending on formatting).

---

???+ example "GATE CS Classic: Addressing Modes & Memory Reference Counting"
    **Question**: Consider a processor with a 16-bit instruction format and a 16-bit data word size. The processor executes the following three instructions independently:

    1. `ADD R1, [R2]` (Register Indirect source, Register destination)
    2. `ADD R1, @A` (Memory Indirect source, Register destination)
    3. `ADD R1, 100[R2]` (Indexed source with 16-bit offset word following the opcode)

    Assume each instruction fetch consumes one memory cycle per word. Calculate the total number of memory cycles (fetch + execute) required for each instruction.

    **Detailed Cycle-by-Cycle Breakdown**:

    <div style="overflow-x: auto; overflow-y: hidden;">

    $$
    \begin{array}{|l|c|c|c|l|}
    \hline
    \textbf{Instruction} & \textbf{Fetch Cycles} & \textbf{EA Cycles} & \textbf{Data Access Cycles} & \textbf{Total Memory Accesses} \\
    \hline
    \text{1. } \texttt{ADD R1, [R2]} & 1 \text{ (Opcode)} & 0 & 1 \text{ (Read Mem}[R2]) & 1 + 0 + 1 = \mathbf{2} \\
    \text{2. } \texttt{ADD R1, @A} & 1 \text{ (Opcode + Addr)} & 1 \text{ (Read Mem}[A]) & 1 \text{ (Read Mem}[EA]) & 1 + 1 + 1 = \mathbf{3} \\
    \text{3. } \texttt{ADD R1, 100[R2]} & 2 \text{ (Opcode + Offset)} & 0 & 1 \text{ (Read Mem}[[R2] + 100]) & 2 + 0 + 1 = \mathbf{3} \\
    \hline
    \end{array}
    $$

    </div>

    - For Instruction 3, notice that because the offset is a full 16-bit word, the CPU must execute **2 instruction fetch cycles** from consecutive memory words before the effective address can be computed.

---

???+ example "GATE 2024 / 2026 Archetype: Auto-Increment Addressing vs. Indexed in Loop Processing"
    **Question**: A processor executes a tight vector sum loop accumulating $N = 1000$ 32-bit integers into register $R_0$. Compare the total memory bus traffic under two architectural implementations:
    - **Implementation A (Indexed Mode)**: Uses `LOAD R1, 0[R2]` followed by `ADD R0, R0, R1` and `ADDI R2, R2, 4`.
    - **Implementation B (Auto-Increment Mode)**: Uses `LOAD R1, (R2)+` followed by `ADD R0, R0, R1`.

    Assume all instructions are 32 bits wide, and the loop branch condition consumes $1$ instruction fetch cycle per iteration.

    **Quantitative Memory Traffic Analysis**:

    $$
    \begin{array}{lll}
    \textbf{Implementation A (Indexed):} & \text{Per-iteration fetches: } 3 \text{ instructions} + 1 \text{ branch} = 4 \text{ words} \\
    & \text{Per-iteration data read: } 1 \text{ word} \\
    & \text{Total per iteration: } 5 \text{ memory references} \\
    & \text{For } N = 1000: 1000 \times 5 = \mathbf{5000 \text{ memory cycles}} \\
    \textbf{Implementation B (Auto-Increment):} & \text{Per-iteration fetches: } 2 \text{ instructions} + 1 \text{ branch} = 3 \text{ words} \\
    & \text{Per-iteration data read: } 1 \text{ word} \\
    & \text{Total per iteration: } 4 \text{ memory references} \\
    & \text{For } N = 1000: 1000 \times 4 = \mathbf{4000 \text{ memory cycles}}
    \end{array}
    $$

    **Performance Advantage**:
    Auto-increment addressing completely eliminates the explicit pointer increment instruction `ADDI R2, R2, 4` by performing $R_2 \leftarrow [R_2] + 4$ in parallel during the load execution cycle, reducing total memory bus traffic by:

    $$ \text{Traffic Reduction} = \frac{5000 - 4000}{5000} \times 100\% = \mathbf{20\%} $$

---

## 7. Common Pitfalls & High-Frequency Exam Traps

!!! danger "⚠️ Trap 1: The Incremented PC in Branch Calculations"
    Always advance the Program Counter before calculating branch offsets:
    
    $$ \text{Displacement} \ne \text{Target} - \text{Current Instruction Address} $$
    
    $$ \text{Displacement} = \text{Target} - (\text{Current Instruction Address} + \text{Instruction Word Size}) $$

!!! warning "⚠️ Trap 2: Confusing Register Indirect with Memory Indirect"
    - **Register Indirect (`[R]`)**: Takes **1** data memory read ($EA$ is already held inside the CPU register).
    - **Memory Indirect (`@A`)**: Takes **2** data memory reads (one read to fetch $EA$ from RAM, a second read to fetch the operand from $EA$).

!!! warning "⚠️ Trap 3: The Endianness String Fallacy"
    Byte sequences (character strings like `"HELLO"`) are stored in strictly ascending byte order on **both Big-Endian and Little-Endian architectures**. Endianness only alters how multi-byte binary values ($16$-bit, $32$-bit, $64$-bit integers and floats) are mapped across those byte addresses.

!!! tip "💡 Mental Shortcut: Kraft's Inequality Quick Check"
    To immediately verify if an expanding opcode assignment is valid on scratch paper, calculate the fraction of the instruction tree consumed:
    
    $$ \sum \frac{\text{Number of instructions at width } l}{2^l} \le 1.0 $$
    
    If the sum exceeds $1.0$, the encoding is mathematically impossible and will produce decoding collisions.