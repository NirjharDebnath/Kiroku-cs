# 05. Cache Memory Architecture

The memory subsystem of a high-performance computer presents a fundamental physical conflict: processors require instructions and data operands at gigahertz clock rates ($\tau < 0.3\text{ ns}$), whereas high-density, economical dynamic random-access memory (DRAM) requires tens of nanoseconds ($50\text{--}100\text{ ns}$) to charge bit-lines and complete a single access cycle. This architectural disparity—known as the **Memory Wall**—would force a modern processor to spend more than $95\%$ of its execution cycles idling in memory stall states if every reference directly targeted main memory.

To resolve this bottleneck, computer architects interpose a hierarchy of small, high-speed static RAM (SRAM) storage buffers called **Cache Memories** between the execution datapath and main memory. The efficacy of cache memory rests on the **Principle of Locality of Reference**, which dictates that physical memory accesses during any given phase of program execution are heavily concentrated within small spatial and temporal subsets of the total address space.

This module provides a publication-grade, mathematically rigorous, and comprehensive treatment of cache memory architecture, covering the principles of locality, the three classical hardware mapping techniques, directory overhead sizing, write policies and memory bus traffic, replacement algorithms, multi-level Average Memory Access Time (AMAT) formulations, inclusion properties, and step-by-step solutions to recent GATE Computer Science examination problems.

---

## 1. Foundations of Cache Memory & Locality of Reference

### 1.1 The Processor-Memory Speed Gap & The Cache Imperative

Microprocessor performance historically grew at approximately $20\%\text{--}55\%$ per year due to clock frequency scaling, pipelining, superscalar issue, and speculative out-of-order execution. Conversely, DRAM access latency improved at a sluggish rate of roughly $5\%\text{--}7\%$ per year.

```mermaid
flowchart TD
    direction TB
    subgraph GapAnalysis["The Memory Wall Conundrum"]
        direction TB
        CORE["<b>Processor Execution Datapath</b><br/>Clock Frequency: 4.0 GHz (&tau; = 0.25 ns)<br/>Executes 2 to 4 instructions per cycle"]
        DRAM["<b>Main Memory (DRAM Subsystem)</b><br/>Access Latency: 60 ns<br/>Requires ~240 processor clock cycles"]
        PENALTY["<b>Memory Stall Cycles</b><br/>Stalls = Memory Accesses &times; Miss Penalty<br/>Stalls dominate total execution time without cache"]
        CORE --> PENALTY
        DRAM --> PENALTY
    end
```

Let a processor operate at a cycle time $\tau = 0.25\text{ ns}$ ($f_{\text{clk}} = 4.0\text{ GHz}$). If the main memory access latency is $T_{\text{MM}} = 60\text{ ns}$, the memory latency expressed in CPU clock cycles is:

$$ \text{Stall Cycles} = \frac{T_{\text{MM}}}{\tau} = \frac{60\text{ ns}}{0.25\text{ ns}} = 240 \text{ cycles} $$

If instruction execution exhibits an ideal $CPI_{\text{ideal}} = 1.0$, and $30\%$ of all instructions perform a data memory reference (in addition to the $100\%$ instruction fetch references), the effective Cycles Per Instruction without cache memory becomes:

$$ CPI_{\text{effective}} = CPI_{\text{ideal}} + \Big( \text{Instruction Fetches} \times 240 \Big) + \Big( 0.30 \times 240 \Big) $$

$$ CPI_{\text{effective}} = 1.0 + 240 + 72 = 313.0 $$

Under this regime, the processor spends $\frac{312}{313} \approx 99.68\%$ of its operational lifetime waiting for memory transfers. Interposing an SRAM cache with an access time of $T_{\text{cache}} = 1\text{ ns}$ ($4\text{ cycles}$) and a hit ratio $H = 0.98$ slashes this overhead:

$$ \text{AMAT} = T_{\text{cache}} + (1 - H) \cdot T_{\text{MM}} = 1\text{ ns} + (0.02 \times 60\text{ ns}) = 1.0\text{ ns} + 1.2\text{ ns} = 2.2\text{ ns} $$

$$ \text{Effective Stall Cycles per Access} = \frac{2.2\text{ ns}}{0.25\text{ ns}} = 8.8 \text{ cycles} $$

This delivers an order-of-magnitude reduction in processor stalls. The viability of this hardware optimization is enabled exclusively by the non-uniform, predictable nature of memory references.

---

### 1.2 Mathematical Formulation of Locality of Reference

During program execution, memory address references form a non-stationary stochastic sequence $\langle a_1, a_2, \dots, a_t, \dots \rangle$, where $a_t \in \{0, 1, \dots, 2^m - 1\}$ denotes the physical address referenced at time step $t$.

```mermaid
flowchart TD
    direction TB
    subgraph LocalitySub["Dual Dimensions of Locality of Reference"]
        direction TB
        subgraph TemporalLoc["Temporal Locality (Locality in Time)"]
            direction TB
            T_DEF["<b>Axiom</b>: If address a is referenced at time t,<br/>it is highly likely to be referenced again at t + &Delta;t."]
            T_SRC["<b>Physical Sources</b>:<br/>&bull; Loop induction variables and counters<br/>&bull; Subroutine call stack frames<br/>&bull; Accumulator variables and hot tables"]
            T_DEF --> T_SRC
        end
        subgraph SpatialLoc["Spatial Locality (Locality in Space)"]
            direction TB
            S_DEF["<b>Axiom</b>: If address a is referenced at time t,<br/>addresses a &plusmn; &delta; in close proximity are likely to be referenced soon."]
            S_SRC["<b>Physical Sources</b>:<br/>&bull; Sequential instruction stream fetching (PC &larr; PC + 4)<br/>&bull; Contiguous array traversals (Row-major layout)<br/>&bull; Consecutive fields within struct/object instances"]
            S_DEF --> S_SRC
        end
    end
```

Mathematically, let $N_{\text{total}} = 2^m$ denote the total physical address space:

1. **Temporal Locality**: For a small time horizon $\Delta t \in [1, \tau_{\text{window}}]$:

$$ P\big(a_{t + \Delta t} = a_t\big) \gg \frac{1}{N_{\text{total}}} $$

2. **Spatial Locality**: For a small spatial displacement vector $\delta \in [-\Delta x, +\Delta x]$:

$$ P\big(a_{t + 1} = a_t + \delta\big) \gg \frac{1}{N_{\text{total}}} $$

Cache architecture exploits **temporal locality** by retaining recently referenced data in fast SRAM storage. It exploits **spatial locality** by transferring data between main memory and cache in contiguous chunks called **Cache Blocks (or Cache Lines)** rather than individual isolated words.

---

### 1.3 Memory Access Patterns in Computer Programs

The degree to which a program benefits from cache memory depends fundamentally on data structure layout and algorithm memory traversal order.

#### 1. Row-Major vs. Column-Major 2D Array Traversals

Consider a 2D matrix $A[N][N]$ containing 32-bit integers ($\text{sizeof}(\text{int}) = 4\text{ bytes}$). In C and C++, 2D arrays are stored in **Row-Major Order** (consecutive elements of a row reside in consecutive memory addresses). Let the cache have a block size $B = 64\text{ bytes}$ (storing $16$ integer elements per block).

```c
// Traversal Pattern 1: Row-Major Traversal (High Spatial Locality)
for (int i = 0; i < N; i++) {
    for (int j = 0; j < N; j++) {
        sum += A[i][j]; // Sequential memory addresses: &A[i][j] = Base + (i*N + j)*4
    }
}

// Traversal Pattern 2: Column-Major Traversal (Pathological Stride)
for (int j = 0; j < N; j++) {
    for (int i = 0; i < N; i++) {
        sum += A[i][j]; // Strided memory addresses: &A[i][j] = Base + (i*N + j)*4
    }
}
```

```mermaid
flowchart TD
    direction TB
    subgraph StrideCompare["Cache Line Utilization Under Different Traversals"]
        direction TB
        subgraph RowMajor["Row-Major Order (Stride = 1 Word)"]
            direction TB
            RM_BLOCK["<b>Cache Block (64 Bytes = 16 Elements)</b><br/>[ A[0][0] | A[0][1] | A[0][2] | ... | A[0][15] ]"]
            RM_STAT["<b>Access Sequence</b>: A[0][0] (Miss) &rarr; A[0][1..15] (15 Hits)<br/><b>Miss Rate</b> = 1 / 16 = 6.25%<br/><b>Spatial Locality Exploitation</b>: 100%"]
            RM_BLOCK --> RM_STAT
        end
        subgraph ColMajor["Column-Major Order (Stride = N Words)"]
            direction TB
            CM_BLOCK["<b>Cache Block Fetched on Miss A[0][0]</b><br/>Contains A[0][0..15], but next access is A[1][0]!"]
            CM_STAT["<b>Address Displacement</b>: Stride = 4 &times; N bytes<br/>If 4N &ge; Cache Capacity, every access misses!<br/><b>Miss Rate</b> &rarr; 100%<br/><b>Spatial Locality Exploitation</b>: 1 / 16 = 6.25%"]
            CM_BLOCK --> CM_STAT
        end
    end
```

For Pattern 1 (Row-Major):
- The access $A[i][0]$ incurs a compulsory cache miss, fetching 64 bytes ($16$ elements) into a cache line.
- The subsequent 15 accesses $A[i][1], A[i][2], \dots, A[i][15]$ result in immediate **cache hits**.
- The miss rate is:

$$ \text{Miss Rate}_{\text{row-major}} = \frac{1}{\text{Elements per Block}} = \frac{1}{B / \text{sizeof(int)}} = \frac{1}{16} = 6.25\% $$

For Pattern 2 (Column-Major):
- Access $A[0][j]$ fetches elements $A[0][j \dots j+15]$.
- The very next access is $A[1][j]$, located at an address offset of $N \times 4\text{ bytes}$.
- If $N \times 4 > B$ and the matrix size exceeds total cache capacity, each block is evicted before its remaining elements are ever read.
- The miss rate approaches:

$$ \text{Miss Rate}_{\text{col-major}} \to 100\% $$

#### 2. Pointer-Chasing & Dynamic Data Structures

Unlike contiguous flat arrays, node-based data structures such as linked lists, binary search trees, and graphs allocate nodes dynamically on the heap via `malloc()`.
- Consecutive nodes are separated by non-uniform memory distances across the heap.
- Accessing node $k+1$ requires reading `node->next` from node $k$ (pointer serialization), preventing hardware prefetchers from recognizing address strides.
- Each 64-byte cache line fetched may contain only a single 16-byte list node, yielding a **Cache Line Utilization Ratio**:

$$ \eta_{\text{utilization}} = \frac{\text{Payload Bytes Utilized}}{\text{Total Block Size } B} = \frac{16\text{ B}}{64\text{ B}} = 25\% $$

The remaining $75\%$ of the fetched block represents wasted bus bandwidth and cache capacity pollution.

---

## 2. Cache Organization & Mapping Architectures

Main memory is partitioned into fixed-size **Blocks** of $B = 2^b$ bytes. Cache memory is partitioned into an identical number of storage slots called **Cache Lines** (or Frames), each of size $B$ bytes. The fundamental design question of cache architecture is: *When a main memory block is brought into the cache, in which cache line may it be placed?*

There are three classical mapping policies:
1. **Direct Mapping**
2. **Fully Associative Mapping**
3. **$k$-Way Set Associative Mapping**

```mermaid
flowchart TD
    direction TB
    subgraph Taxonomy["Taxonomy of Cache Mapping Architectures"]
        direction TB
        MAP["<b>Cache Mapping Policy</b>"]
        DM["<b>Direct Mapping</b><br/>Associativity k = 1<br/>1 Line per Set<br/>Set Index = Block mod N"]
        SA["<b>k-Way Set Associative</b><br/>1 < k < N<br/>k Lines per Set<br/>Set Index = Block mod S"]
        FA["<b>Fully Associative</b><br/>Associativity k = N<br/>Entire Cache is 1 Set<br/>Block placed anywhere"]
        
        MAP --> DM
        MAP --> SA
        MAP --> FA
    end
```

---

### 2.1 Parameter Definitions & Universal Bit-Split Framework

Let the target system be characterized by the following standard architectural parameters:

| Parameter | Symbol | Mathematical Relation | Description |
| :--- | :---: | :---: | :--- |
| **Physical Address Width** | $m$ | $m = \log_2(\text{Address Space in Bytes})$ | Total bits in physical address bus |
| **Cache Data Capacity** | $C$ | $C = 2^c\text{ bytes}$ | Total capacity of data SRAM (excluding tags) |
| **Block / Line Size** | $B$ | $B = 2^b\text{ bytes}$ | Size of a single data block |
| **Total Cache Lines** | $N$ | $N = \frac{C}{B} = 2^{c - b}$ | Total line frames in cache |
| **Associativity** | $k$ | $k = 2^a$ | Number of lines per set |
| **Total Sets** | $S$ | $S = \frac{N}{k} = \frac{C}{k \cdot B} = 2^{c - b - a}$ | Number of independent sets |

Every physical memory address generated by the CPU is decoded by hardware into three distinct fields:

```
+------------------------+------------------------+------------------------+
|       Tag Field        |    Index / Set Field   |   Block / Byte Offset  |
|       (t bits)         |        (s bits)        |        (w bits)        |
+------------------------+------------------------+------------------------+
```

The universal conservation equation governing physical address partitioning is:

$$ \boxed{m = t + s + w} $$

where:
- **Block Offset ($w$ bits)**: Selects the exact byte or word within the $B$-byte cache line. Always $w = \log_2(B)$.
- **Index Field ($s$ bits)**: Selects the set (or direct-mapped line) where the block must reside. $s = \log_2(S)$.
- **Tag Field ($t$ bits)**: Stored alongside the cache line in the directory to uniquely identify which memory block is currently cached. $t = m - (s + w)$.

---

### 2.2 Direct-Mapped Cache Architecture

In a direct-mapped cache, each main memory block maps to **exactly one** predetermined cache line. The mapping function is governed strictly by the modulo operator:

$$ \boxed{\text{Line Index} = (\text{Block Number}) \bmod N} $$

where $\text{Block Number} = \lfloor \text{Physical Address} / B \rfloor$.

#### 1. Address Bit Partitioning
Since there are $N = 2^{c - b}$ total lines, selecting a line requires $r = c - b$ bits:

$$ w = \log_2(B) = b $$

$$ r = \log_2(N) = \log_2\left(\frac{C}{B}\right) = c - b $$

$$ t = m - (r + w) = m - (c - b + b) = m - c $$

!!! tip "💡 Mathematical Invariant: Direct-Mapped Tag Bits"
    In any direct-mapped byte-addressable cache:
    
    $$ t = m - \log_2(C) $$
    
    The number of tag bits depends solely on the physical address size $m$ and total cache capacity $C$; it is completely independent of the block size $B$!

#### 2. Hardware Datapath & Lookup Mechanics

```mermaid
flowchart TD
    direction TB
    subgraph DirectMapped["Direct-Mapped Hardware Datapath"]
        direction TB
        ADDR["32-bit Physical Address"] --> TAG_F["Tag: [31..14] (18 bits)"]
        ADDR --> IDX_F["Line Index: [13..6] (8 bits = 256 lines)"]
        ADDR --> OFF_F["Byte Offset: [5..0] (6 bits = 64 bytes)"]
        
        IDX_F --> DEC["8-to-256 Line Decoder"]
        DEC --> LINE_SEL["Select Line i in SRAM"]
        
        LINE_SEL --> TAG_RAM["Tag Directory [Line i]<br/>(18-bit Stored Tag + Valid Bit)"]
        LINE_SEL --> DATA_RAM["Data SRAM [Line i]<br/>(64 Bytes Payload)"]
        
        TAG_RAM --> CMP["Single 18-bit Comparator"]
        TAG_F --> CMP
        TAG_RAM --> V_BIT["Valid Bit Check"]
        
        CMP & V_BIT --> AND_GATE["AND Gate &rarr; HIT / MISS"]
        
        DATA_RAM --> MUX["Data Byte MUX"]
        OFF_F --> MUX
        AND_GATE -->|"Enable"| MUX
        MUX --> WORD_OUT["Target Byte / Word to CPU"]
    end
```

Hardware steps during a direct-mapped read lookup:
1. **Index Decoding**: The $r$-bit line index is routed to an $r$-to-$2^r$ decoder to activate the target line.
2. **Tag Comparison & Validation**: The $t$ bits stored in the directory for that line are compared against the $t$ bits of the requested address using a **single** $t$-bit digital comparator. Concurrently, the line's Valid Bit is checked.
3. **Hit/Miss Generation**: If the tags match and $\text{Valid} = 1$, a **Cache Hit** signal is asserted.
4. **Data Multiplexing**: The $w$-bit block offset selects the requested byte/word from the 64-byte payload.
5. **Access Latency**: Extremely fast because line selection requires no multiplexer searching, and tag comparison occurs against only one line.

#### 3. The Ping-Pong Thrashing Problem (Conflict Misses)

The major limitation of direct-mapped caches is their zero placement flexibility. If two active memory blocks have addresses that share identical index bits, they map to the exact same cache line:

$$ \text{Block}_1 \equiv \text{Block}_2 \pmod N $$

If a loop alternates between accessing these two blocks, they continuously evict each other on every iteration—a pathology known as **Cache Thrashing** or the **Ping-Pong Effect**. The hit rate collapses to $0\%$, even if the remainder of the cache is entirely empty.

---

### 2.3 Fully Associative Cache Architecture

In a fully associative cache, the constraint between block address and cache location is entirely removed. A memory block may be placed in **any** arbitrary cache line.

#### 1. Address Bit Partitioning
Because any block can reside anywhere, there is no concept of a line index:

$$ s = 0 \text{ bits} $$

$$ w = \log_2(B) = b $$

$$ t = m - w = m - b $$

The tag field comprises all address bits other than the block offset.

#### 2. Hardware Datapath & Content-Addressable Memory (CAM)

Because a block could reside in any of the $N$ cache lines, locating a block requires searching **all $N$ cache lines simultaneously in parallel**.

```mermaid
flowchart TD
    direction TB
    subgraph FullyAssociative["Fully Associative Hardware Datapath"]
        direction TB
        ADDR["32-bit Physical Address"] --> TAG_F["Tag Field: [31..6] (26 bits)"]
        ADDR --> OFF_F["Byte Offset: [5..0] (6 bits = 64 bytes)"]
        
        TAG_F --> CMP0["Comparator 0"]
        TAG_F --> CMP1["Comparator 1"]
        TAG_F --> CMPN["Comparator N-1"]
        
        DIR0["Tag Directory Line 0"] --> CMP0
        DIR1["Tag Directory Line 1"] --> CMP1
        DIRN["Tag Directory Line N-1"] --> CMPN
        
        CMP0 & CMP1 & CMPN --> OR_HIT["N-to-1 Priority Encoder & OR Gate &rarr; HIT / MISS"]
        OR_HIT -->|"Select Matching Line"| DATA_ARRAY["Data SRAM Array (N Lines)"]
        DATA_ARRAY --> MUX["Data Byte MUX"]
        OFF_F --> MUX
        MUX --> OUT["Target Byte / Word to CPU"]
    end
```

#### 3. Trade-Offs & Physical Limitations
- **Zero Conflict Misses**: Conflict misses are mathematically reduced to zero. A block is evicted only when the entire cache is full (capacity miss).
- **Hardware Prohibitive**: Requires $N$ physical comparators, each $(m - b)$ bits wide. For a modest $64\text{ KB}$ cache with $64\text{ B}$ lines ($N = 1024$ lines), hardware would require $1024$ 26-bit comparators operating in parallel.
- **Physical Scaling Limit**: Area overhead, capacitive bus loading, power dissipation, and thermal output make large fully associative caches unroutable. Consequently, full associativity is restricted to small, critical buffers like Translation Lookaside Buffers (TLBs) containing $32\text{--}128$ entries.

---

### 2.4 $k$-Way Set Associative Cache Architecture

Set associative caching is an elegant hybrid architecture that balances the fast lookup latency and simple hardware of direct mapping with the conflict-resilience of full associativity.

The cache's $N$ lines are partitioned into $S$ disjoint **Sets**, where each set contains exactly $k$ cache lines:

$$ S = \frac{N}{k} = \frac{C}{k \cdot B} $$

- A memory block maps to a **unique set** using a modulo hash.
- Within that mapped set, the block may be placed in **any of the $k$ lines**.

$$ \boxed{\text{Set Index} = (\text{Block Number}) \bmod S} $$

#### 1. Address Bit Partitioning
For associativity $k = 2^a$:

$$ w = \log_2(B) = b $$

$$ s = \log_2(S) = \log_2\left(\frac{C}{k \cdot B}\right) = c - b - a $$

$$ t = m - (s + w) = m - (c - a) $$

#### 2. Hardware Datapath & Lookup Mechanics

```mermaid
flowchart TD
    direction TB
    subgraph SetAssoc["k-Way Set Associative Hardware Datapath (k = 4)"]
        direction TB
        ADDR["32-bit Physical Address"] --> TAG_F["Tag: [31..14] (18 bits)"]
        ADDR --> SET_F["Set Index: [13..6] (8 bits = 256 Sets)"]
        ADDR --> OFF_F["Byte Offset: [5..0] (6 bits = 64 bytes)"]
        
        SET_F --> DEC["8-to-256 Set Decoder"]
        DEC --> SET_ACT["Activate Set i (Contains 4 Lines: Way 0..3)"]
        
        SET_ACT --> W0["Way 0: Tag0 + Valid0"]
        SET_ACT --> W1["Way 1: Tag1 + Valid1"]
        SET_ACT --> W2["Way 2: Tag2 + Valid2"]
        SET_ACT --> W3["Way 3: Tag3 + Valid3"]
        
        TAG_F --> C0["Comparator 0"]
        TAG_F --> C1["Comparator 1"]
        TAG_F --> C2["Comparator 2"]
        TAG_F --> C3["Comparator 3"]
        
        W0 --> C0
        W1 --> C1
        W2 --> C2
        W3 --> C3
        
        C0 & C1 & C2 & C3 --> HIT_LOGIC["Hit Logic (OR Gate) & Way Encoder"]
        HIT_LOGIC -->|"Hit Way Select"| WAY_MUX["4-to-1 Way Data MUX"]
        
        SET_ACT --> D0["Data Way 0"]
        SET_ACT --> D1["Data Way 1"]
        SET_ACT --> D2["Data Way 2"]
        SET_ACT --> D3["Data Way 3"]
        
        D0 & D1 & D2 & D3 --> WAY_MUX
        WAY_MUX --> BYTE_MUX["Byte Select MUX"]
        OFF_F --> BYTE_MUX
        BYTE_MUX --> DATA_OUT["Requested Data Word"]
    end
```

Lookup operations:
1. The $s$-bit set index decodes and enables all $k$ lines in parallel.
2. The $t$-bit tag of the incoming address is compared simultaneously against the $k$ stored tags using exactly $k$ parallel comparators.
3. If any comparator signals a match and that line's valid bit is 1, a **Cache Hit** is signaled.
4. The matching comparator output drives a $k$-to-1 multiplexer to route the corresponding data way to the processor.

#### 3. The Unifying Architectural Continuum

Direct-mapped and fully associative caches are simply extremal degenerate instances of $k$-way set associative caching:
- When $k = 1$: $S = N$, $s = \log_2(N) = c - b$. The cache degenerates to **Direct Mapped**.
- When $k = N$: $S = 1$, $s = 0$. The cache degenerates to **Fully Associative**.

```mermaid
flowchart TD
    direction TB
    subgraph Continuum["The Associativity Continuum Spectrum"]
        direction TB
        K1["<b>k = 1: Direct Mapped</b><br/>Hardware: 1 Comparator<br/>Hit Latency: Minimum<br/>Conflict Misses: Maximum"]
        K2["<b>k = 2 to 8: Set Associative</b><br/>Hardware: 2 to 8 Comparators<br/>Hit Latency: Low to Moderate<br/>Conflict Misses: Substantially Reduced"]
        KN["<b>k = N: Fully Associative</b><br/>Hardware: N Comparators<br/>Hit Latency: High<br/>Conflict Misses: Zero"]
        
        K1 -->|"Increasing Associativity (k)"| K2
        K2 -->|"Increasing Associativity (k)"| KN
    end
```

#### 4. The Law of Diminishing Returns in Associativity
Simulations across standard SPEC CPU benchmarks demonstrate that increasing associativity from 1-way to 2-way eliminates approximately $40\%\text{--}50\%$ of conflict misses. Moving from 2-way to 4-way removes an additional $20\%$. Beyond 8-way, miss rate reductions become marginal, while comparator power dissipation, capacitive loading, and $k$-to-1 MUX propagation delays increase linearly. Hence, modern processors typically deploy 4-way or 8-way L1 caches and 8-way to 16-way L2/L3 caches.

---

### 2.5 Word-Addressable vs. Byte-Addressable Memory Systems

A common source of errors in cache numerical problems is the addressing granularity of main memory.

```mermaid
flowchart TD
    direction TB
    subgraph AddrGranularity["Address Space Granularity Comparison"]
        direction TB
        subgraph ByteAddr["Byte-Addressable Architecture"]
            direction TB
            BA_DESC["Each unique address points to 1 Byte (8 bits).<br/>Block Size = B Bytes &rarr; Offset = log2(B) bits."]
        end
        subgraph WordAddr["Word-Addressable Architecture (Word Size = W Bytes)"]
            direction TB
            WA_DESC["Each unique address points to 1 Word of W Bytes.<br/>Block Size = B Bytes = B / W Words.<br/>Offset = log2(B / W) bits."]
        end
    end
```

!!! danger "⚠️ Critical Exam Trap: Word-Addressable Offset Formulation"
    Let a system have a physical address bus of $m$ bits, a block size of $B$ bytes, and a memory word width of $W = 2^w$ bytes (e.g. $W = 4\text{ bytes}$ for a 32-bit word):
    
    1. **Byte-Addressable Memory**:
       - Number of addressable units per block $= B$.
       - Block Offset bits:
       
    $$ \text{Offset} = \log_2(B) $$
       
    2. **Word-Addressable Memory**:
       - Number of addressable units per block $= \frac{B}{W} = \frac{B}{4}$.
       - Block Offset bits:
       
    $$ \text{Offset} = \log_2\left(\frac{B}{W}\right) = \log_2(B) - \log_2(W) $$
       
    Never compute $\log_2(B)$ directly if memory is word-addressable!

---

## 3. Cache Directory Overhead & Memory Sizing Analysis

When a manufacturer specifies a "$64\text{ KB}$ Cache", that number refers strictly to the **Data Store Payload Capacity** ($C = 64\text{ KB} = 65,536\text{ bytes}$). However, the cache subsystem requires an auxiliary on-chip memory array called the **Tag Directory** (or Metadata Store) to track addresses, line validity, modification states, and replacement rankings.

```mermaid
flowchart TD
    direction TB
    subgraph CacheLineAnatomy["Anatomical Dissection of a Single Cache Line"]
        direction TB
        subgraph DirectoryEntry["Directory Overhead Store (Per Line)"]
            direction TB
            VB["<b>Valid Bit (V)</b><br/>1 bit: Cold reset / valid data"]
            DB["<b>Dirty Bit (D)</b><br/>1 bit: Modified line (Write-Back)"]
            RB["<b>Replacement Bits (R)</b><br/>log2(k) bits (LRU / FIFO)"]
            TB["<b>Tag Field (t)</b><br/>High-order address bits"]
            VB --- DB --- RB --- TB
        end
        subgraph DataPayload["Data Store Payload (Per Line)"]
            direction TB
            DATA["<b>Block Data Payload</b><br/>B Bytes = B &times; 8 bits of actual cached program operands"]
        end
        DirectoryEntry --- DataPayload
    end
```

---

### 3.1 Field Components of a Directory Entry

For a cache with $N = \frac{C}{B}$ total lines and associativity $k$:

1. **Tag Field ($t$ bits)**:
   Stores the upper bits of the physical address to distinguish between different memory blocks that map to the same set.
   
$$ t = m - \log_2\left(\frac{C}{k \cdot B}\right) - \log_2(B) $$

2. **Valid Bit ($1\text{ bit}$)**:
   Asserted high ($1$) when the line contains a valid memory block. Reset to low ($0$) upon system boot, processor reset, or cache flush/invalidation commands.

3. **Dirty / Modified Bit ($1\text{ bit}$)**:
   Mandatory in **Write-Back** caches. Set to $1$ when the CPU executes a write to the line. Signals whether the line must be written back to DRAM upon eviction. (In Write-Through caches, the dirty bit is omitted: $0\text{ bits}$).

4. **Replacement Policy Bits ($R_{\text{bits}}$)**:
   Tracks access history among lines within a set:
   - For **LRU** using counter-based tracking: $\lceil \log_2 k \rceil$ bits per line.
   - For **LRU** using triangular bit matrices: $\frac{k(k - 1)}{2}$ bits per set $\implies \frac{k - 1}{2}$ bits per line.
   - For **FIFO**: $\lceil \log_2 k \rceil$ bits per set $\implies \frac{\lceil \log_2 k \rceil}{k}$ bits per line.
   - For **Direct-Mapped ($k = 1$)**: Exactly $0$ replacement bits.
   - For **Pseudo-LRU (Tree-PLRU)**: $k - 1$ bits per set $\implies \frac{k - 1}{k}$ bits per line.

---

### 3.2 Master Tag Directory Size Formulations

Let $L_{\text{entry}}$ represent the total metadata bits required per cache line:

$$ L_{\text{entry}} = t + 1_{\text{valid}} + 1_{\text{dirty}} + R_{\text{bits}} \quad \text{bits} $$

The total storage capacity of the Tag Directory is:

$$ \boxed{S_{\text{dir}} = N \times L_{\text{entry}} = \left(\frac{C}{B}\right) \times \Big[ t + 1_{\text{valid}} + 1_{\text{dirty}} + R_{\text{bits}} \Big] \quad \text{bits}} $$

To convert this value into bytes:

$$ S_{\text{dir (Bytes)}} = \frac{S_{\text{dir}}}{8} \quad \text{Bytes} $$

The total physical SRAM footprint of the on-chip cache subsystem is the sum of the data payload and directory overhead:

$$ \boxed{S_{\text{total}} = S_{\text{data}} + S_{\text{dir}} = (C \times 8) + S_{\text{dir}} \quad \text{bits}} $$

The percentage directory overhead is defined as:

$$ \eta_{\text{overhead}} = \left( \frac{S_{\text{dir}}}{C \times 8} \right) \times 100\% $$

---

### 3.3 Scaling Trends in Cache Directory Overhead

To understand how directory overhead behaves as cache design parameters scale, consider the following trade-offs:

1. **Impact of Block Size ($B$)**:
   As block size $B$ increases for a fixed capacity $C$, the number of lines $N = C/B$ decreases proportionally. Simultaneously, offset bits $w = \log_2(B)$ increase, which reduces tag bits $t = m - s - w$. Consequently, **larger block sizes dramatically reduce tag directory overhead**.
2. **Impact of Associativity ($k$)**:
   As associativity $k$ increases, the number of sets $S = N/k$ decreases, which increases tag bits $t = m - \log_2(S) - w$. Additionally, the replacement bits $R_{\text{bits}} = \lceil \log_2 k \rceil$ increase. Hence, **higher associativity increases tag directory overhead**.

| Parameter Variation | Number of Lines ($N$) | Tag Bits ($t$) | Replacement Bits | Total Directory Overhead |
| :--- | :---: | :---: | :---: | :---: |
| **Increase Capacity ($C \uparrow$)** | Increases ($\propto C$) | Decreases | Constant | Increases linearly |
| **Increase Block Size ($B \uparrow$)** | Decreases ($\propto 1/B$) | Decreases | Constant | **Decreases sharply** |
| **Increase Associativity ($k \uparrow$)**| Constant | Increases | Increases | Increases moderately |

---

## 4. Cache Write Policies & Memory Bus Traffic

Memory read operations are intrinsically non-destructive and uniform: on a read miss, the processor loads the missing block from main memory and resumes execution. Conversely, memory write operations alter data, introducing coherence issues between the SRAM cache and DRAM main memory.

Cache write architectures are partitioned into two orthogonal design choices:
1. **Write Hit Policy**: What happens when the written address is currently resident in the cache?
2. **Write Miss Policy**: What happens when the written address is not resident in the cache?

```mermaid
flowchart TD
    direction TB
    subgraph WriteTaxonomy["Taxonomy of Cache Write Architectural Policies"]
        direction TB
        subgraph HitPolicies["Write Hit Policies"]
            direction TB
            WT["<b>Write-Through</b><br/>Update Cache and DRAM simultaneously.<br/>Memory is always consistent.<br/>Requires Write Buffer to hide latency."]
            WB["<b>Write-Back (Copy-Back)</b><br/>Update Cache line only; set Dirty Bit = 1.<br/>DRAM updated only upon dirty line eviction.<br/>Drastically reduces memory bus traffic."]
        end
        subgraph MissPolicies["Write Miss Policies"]
            direction TB
            WA["<b>Write-Allocate (Fetch-on-Write)</b><br/>Fetch missing block from DRAM into cache.<br/>Perform write to newly allocated line.<br/>Standard partner for Write-Back."]
            NWA["<b>No-Write-Allocate (Write-Around)</b><br/>Bypass cache entirely.<br/>Write data directly to DRAM.<br/>Standard partner for Write-Through."]
        end
    end
```

---

### 4.1 Write Hit Policies: Write-Through vs. Write-Back

#### 1. Write-Through (Store-Through)
- Every write operation updates both the cache line and the corresponding main memory location concurrently.
- **Advantage**: Memory is always identical to cache (strict consistency). Read misses never trigger writeback cycles. Fault tolerance is high, and multi-core coherence is simplified.
- **Disadvantage**: Memory write latency is incurred on every write. If writes represent $15\%\text{--}25\%$ of instructions, the CPU stalls constantly on the slow DRAM bus.

To decouple CPU execution from DRAM write latency, architects introduce a FIFO **Write Buffer**:

```mermaid
flowchart TD
    direction TB
    subgraph WriteBufferArch["Write-Through with Write Buffer FIFO"]
        direction TB
        CPU["<b>Processor Core</b><br/>Executes STORE instruction"] -->|"Write Word & Address"| CACHE["<b>L1 Cache Array</b><br/>Update line instantly"]
        CPU -->|"Write Word & Address"| WBUF["<b>Write Buffer (FIFO Queue)</b><br/>Holds 4 to 8 pending writes"]
        WBUF -->|"Asynchronous Drain"| BUS["<b>System Memory Bus</b><br/>Streams writes to DRAM"]
        BUS --> DRAM["<b>Main Memory (DRAM)</b>"]
    end
```

If the CPU generates writes faster than the memory bus can drain the buffer, the write buffer becomes saturated, and the processor is forced to stall until an entry frees up.

#### 2. Write-Back (Copy-Back)
- Write operations update **only the cache line**; the main memory copy remains stale.
- The cache line's **Dirty Bit** is set to $1$.
- Main memory is updated only when a dirty line is evicted to make room for a newly fetched block.
- **Advantage**: If a location is updated multiple times in a tight loop, all writes occur at SRAM speeds ($0.5\text{ ns}$) with zero memory bus traffic.
- **Disadvantage**: Complex eviction logic; main memory contains stale data; requires dirty bit tracking.

---

### 4.2 Write Miss Policies: Write-Allocate vs. No-Write-Allocate

#### 1. Write-Allocate (Fetch-on-Write)
- On a write miss, the missing block is loaded from main memory into the cache, exactly like a read miss.
- The target word is then updated in the newly loaded cache line.
- Capitalizes on spatial and temporal locality of writes: subsequent writes to the same block hit in the cache.

#### 2. No-Write-Allocate (Write-Around)
- On a write miss, the block is **not** fetched into the cache.
- The data is written directly to main memory, bypassing the cache entirely.
- Prevents cache pollution if the program performs cold one-off writes to large memory buffers (e.g. `memset()` or initialization loops).

---

### 4.3 Standard Policy Pairings & Architectural Rationale

While any combination is technically possible, processors overwhelmingly converge on two standard pairings:

1. **Write-Back with Write-Allocate (WBWA)**:
   When a write misses, the block is fetched into the cache, modified, and marked dirty. Subsequent reads and writes to that block hit locally at high speed. This pairing yields the lowest total memory bus bandwidth consumption.

2. **Write-Through with No-Write-Allocate (WTNWA)**:
   Since every write must travel to main memory anyway, loading the block on a write miss provides no bandwidth benefit. Bypassing the cache avoids evicting potentially useful cache lines.

| Metric | Write-Through + No-Write-Allocate | Write-Back + Write-Allocate |
| :--- | :--- | :--- |
| **DRAM Write Traffic** | Proportional to total write references ($100\%$ of writes) | Proportional only to dirty block evictions |
| **Hardware Complexity**| Low (no dirty bits, simple replacement) | Moderate (dirty bits, writeback buffers) |
| **Cache Miss Latency**  | Uniform ($T_{\text{fetch}}$) | Variable ($(1 + P_{\text{dirty}}) \cdot T_{\text{block}}$) |
| **Main Memory State**   | Always strictly coherent | Stale until dirty line eviction |
| **Common Deployment**   | Embedded cores, L1 I-cache (read-only) | High-performance L1-D, L2, L3 caches |

---

### 4.4 Mathematical Write Penalty & Memory Bus Traffic Formulations

#### 1. Eviction Miss Penalty in Write-Back Caches
In a Write-Back cache, when a miss forces the eviction of a line:
- If the victim line is clean ($\text{Dirty} = 0$), it is discarded instantly with zero writeback latency.
- If the victim line is dirty ($\text{Dirty} = 1$), it must be written to main memory before (or concurrent with) fetching the new block.

Let:
- $T_{\text{block}}$: Time required to transfer one block between cache and main memory.
- $P_{\text{dirty}}$: Probability that an evicted block is dirty ($0 \le P_{\text{dirty}} \le 1$).

The average miss penalty in a Write-Back cache is:

$$ \boxed{T_{\text{miss\_penalty}} = T_{\text{read\_block}} + P_{\text{dirty}} \cdot T_{\text{writeback\_block}} = (1 + P_{\text{dirty}}) \cdot T_{\text{block}}} $$

If $P_{\text{dirty}} = 0.40$ and block transfer latency is $50\text{ ns}$:

$$ T_{\text{miss\_penalty}} = (1 + 0.40) \times 50\text{ ns} = 70\text{ ns} $$

#### 2. Comparative Bus Traffic Derivation
Let a program execute $I$ total memory references, with a fraction $f_{\text{read}}$ reads and $f_{\text{write}}$ writes ($f_{\text{read}} + f_{\text{write}} = 1$). Let the cache miss rate be $m$, and let each word be $4\text{ bytes}$ while block size is $B\text{ bytes}$.

1. **Write-Through with No-Write-Allocate**:
   - Every read miss fetches a block: $I \cdot f_{\text{read}} \cdot m \cdot B$ bytes.
   - Every write transfers 1 word to DRAM: $I \cdot f_{\text{write}} \cdot 4$ bytes.
   
$$ \text{Traffic}_{\text{WT}} = I \cdot \Big[ f_{\text{read}} \cdot m \cdot B + f_{\text{write}} \cdot 4 \Big] \quad \text{bytes} $$

2. **Write-Back with Write-Allocate**:
   - Every miss (read or write) fetches a block: $I \cdot m \cdot B$ bytes.
   - A fraction $P_{\text{dirty}}$ of evictions writes a block back: $I \cdot m \cdot P_{\text{dirty}} \cdot B$ bytes.
   
$$ \text{Traffic}_{\text{WB}} = I \cdot m \cdot B \cdot (1 + P_{\text{dirty}}) \quad \text{bytes} $$

---

## 5. Cache Replacement Policies & Algorithmic Traces

When a cache miss occurs in a fully associative or $k$-way set associative cache, and the target set is completely filled with valid blocks, hardware must select an existing block to be evicted. This selection is governed by the **Cache Replacement Policy**.

---

### 5.1 Mark Hill's 3Cs (+1) Miss Taxonomy

To analyze replacement behavior, computer architects classify cache misses into three distinct primary categories (the **3Cs model**, formulated by Mark Hill), plus a fourth category for multiprocessor systems:

```mermaid
flowchart TD
    direction TB
    subgraph MissTaxonomy["The 3Cs (+1) Cache Miss Classification"]
        direction TB
        C1["<b>1. Compulsory (Cold) Misses</b><br/>First access to a block.<br/>Unavoidable regardless of cache size or associativity.<br/>Reduced only by larger block sizes or prefetching."]
        C2["<b>2. Capacity Misses</b><br/>Occurs because cache cannot hold all blocks in the program's working set.<br/>Occurs even in a Fully Associative cache of identical capacity.<br/>Reduced by increasing cache size."]
        C3["<b>3. Conflict (Collision) Misses</b><br/>Occurs when multiple active blocks map to the same set.<br/>Absent in a Fully Associative cache.<br/>Reduced by increasing associativity (k)."]
        C4["<b>4. Coherence Misses (Multiprocessor)</b><br/>Occurs when an external processor invalidates a line via bus snooping."]
        
        C1 --- C2 --- C3 --- C4
    end
```

!!! tip "💡 Analytical Definition of Conflict Misses"
    To mathematically isolate the number of conflict misses in an experiment:
    
    $$ \text{Conflict Misses} = \text{Misses}_{\text{k-Way Cache}} - \text{Misses}_{\text{Fully Associative Cache of Same Capacity}} $$

---

### 5.2 Least Recently Used (LRU)

The LRU replacement policy dictates that the block evicted is the one that has remained unreferenced for the longest period of time. It directly implements the temporal locality principle: if a block has not been accessed recently, it is least likely to be needed soon.

#### 1. Hardware Implementation A: Counter-Based Aging Registers
- Each cache line maintains an age counter register of $\lceil \log_2 k \rceil$ bits.
- **On a Cache Hit to Way $i$**:
  - The counter of Way $i$ is reset to $0$.
  - All lines in the set whose counter value was less than Way $i$'s old value are incremented by $1$.
- **On a Cache Miss**:
  - The line whose counter equals $k - 1$ (the oldest) is selected as the eviction victim.
  - The newly loaded line has its counter set to $0$, and all other counters are incremented by $1$.
- **Hardware Cost**: Requires comparison logic and multi-bit adders for every line, making true LRU prohibitive for $k \ge 16$.

#### 2. Hardware Implementation B: Triangular Bit Matrix LRU
For a $k$-way set, hardware implements a $k \times k$ triangular matrix of flip-flops ($k(k - 1)/2$ bits total per set).
- When Way $i$ is accessed:
  - All bits in row $i$ of the matrix are asserted to $1$.
  - All bits in column $i$ of the matrix are cleared to $0$.
- The victim line is determined by finding the row containing all zeros.
- Completely eliminates multi-bit adders and counters.

```mermaid
flowchart TD
    direction TB
    subgraph MatrixLRU["Triangular Matrix LRU for k = 4 (6 Bits Total)"]
        direction TB
        M_DESC["Matrix Flip-Flops: M[i][j] for i &ne; j<br/>Access Way i: Set Row i = 1, Set Col i = 0<br/>Victim Way = Row with all 0s"]
        M_GRID["<b>Current State after Access Sequence</b><br/>Row 0: [ -  0  1  0 ] &rarr; Sum = 1<br/>Row 1: [ 1  -  1  1 ] &rarr; Sum = 3 (Most Recently Used)<br/>Row 2: [ 0  0  -  0 ] &rarr; Sum = 0 (Victim &rarr; LRU!)<br/>Row 3: [ 1  0  1  - ] &rarr; Sum = 2"]
        M_DESC --> M_GRID
    end
```

---

### 5.3 First-In, First-Out (FIFO)

FIFO treats the lines in each set as a cyclic circular queue.
- When an eviction is required, the line that has resided in the cache for the longest continuous duration is evicted, regardless of how frequently or recently it was accessed.
- **Hardware Cost**: Requires only a single $\lceil \log_2 k \rceil$-bit circular pointer per set.
- **Pathology**: Frequently accessed global tables or loop induction variables are routinely evicted simply because they were loaded earlier, triggering **Belady's Anomaly** where increasing cache capacity can paradoxically increase the miss count.

---

### 5.4 Optimal Replacement Policy (Belady's MIN / Clairvoyant)

Formulated by László Bélády, the Optimal policy evicts the block that will not be referenced for the longest duration in the future.
- **Theoretical Lower Bound**: Provides the absolute mathematical minimum miss rate achievable for any given sequence and capacity.
- **Physical Realizability**: Unrealizable in physical computer hardware because it requires clairvoyant foreknowledge of future memory references. It serves exclusively as a theoretical benchmark against which practical policies are evaluated.

---

### 5.5 Pseudo-LRU (Tree-PLRU)

Modern superscalar processors with high associativity ($k = 8, 16$) avoid the hardware cost of true LRU by implementing **Tree-based Pseudo-LRU (Tree-PLRU)**.

For a $k$-way set (where $k$ is a power of 2), a binary decision tree containing $k - 1$ state bits is maintained per set:
- For $k = 4$: 3 bits ($B_0, B_1, B_2$).
- For $k = 8$: 7 bits ($B_0, B_1, \dots, B_6$).
- For $k = 16$: 15 bits.

```mermaid
flowchart TD
    direction TB
    subgraph TreePLRU["Tree-PLRU Architecture for 4-Way Set Associative (3 Bits)"]
        direction TB
        B0{"B0<br/>Root Node"}
        B1{"B1<br/>Left Child"}
        B2{"B2<br/>Right Child"}
        
        W0["Way 0"]
        W1["Way 1"]
        W2["Way 2"]
        W3["Way 3"]
        
        B0 -->|"0"| B1
        B0 -->|"1"| B2
        B1 -->|"0"| W0
        B1 -->|"1"| W1
        B2 -->|"0"| W2
        B2 -->|"1"| W3
    end
```

#### State Transition & Eviction Rules:
1. **Finding the Eviction Victim**:
   Begin at the root node $B_0$. Follow the pointers indicated by the bits: a bit value of $0$ directs search to the left subtree, while a bit value of $1$ directs search to the right subtree. The terminal leaf node is selected as the victim.
2. **Updating State on an Access to Way $i$**:
   Trace the path from the root to the accessed leaf Way $i$. Flip each bit on that path to point in the **opposite direction** (away from the accessed way).
3. **Hardware Advantage**: Requires only $k - 1$ bits per set (e.g. 7 bits for 8-way, versus $8 \times 3 = 24$ bits for true counter LRU), requires zero arithmetic adders, and operates in single-cycle log-time.

---

### 5.6 Comprehensive Comparison of Replacement Policies

| Metric | True LRU (Counters) | True LRU (Matrix) | Tree-PLRU | FIFO | Optimal (MIN) | Random |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bits per Set ($k = 8$)** | $8 \times 3 = 24\text{ bits}$ | $28\text{ bits}$ | $\mathbf{7\text{ bits}}$ | $3\text{ bits}$ | Unrealizable | $0\text{ bits}$ |
| **Hardware Complexity** | High (comparators/adders)| Moderate (gates) | **Very Low (tree)** | Lowest | Infinite | Minimal (LFSR) |
| **Hit Ratio Quality**   | Optimal for temporal | Optimal for temporal | $\approx 97\%\text{ of LRU}$ | Sub-optimal | Global Upper Bound | Good for $k \ge 16$|
| **Belady's Anomaly**    | Immune | Immune | Immune | **Vulnerable** | Immune | Immune |

---

## 6. Average Memory Access Time (AMAT) & Multi-Level Hierarchies

The primary performance metric of a memory subsystem is the **Average Memory Access Time (AMAT)**, which reflects the average latency experienced by the processor execution pipeline across all memory reference instructions.

---

### 6.1 Single-Level Cache Systems

There are two primary architectural models for how a processor accesses a single-level cache and main memory:

```mermaid
flowchart TD
    direction TB
    subgraph AMATModels["Single-Level Access Models"]
        direction TB
        subgraph HierarchicalModel["1. Hierarchical Access Model (Series)"]
            direction TB
            H_STEP1["CPU checks Cache first (Latency = Tc)"]
            H_STEP2["If Hit: Return data immediately.<br/>If Miss: Access Main Memory (Latency = Tc + Tmm)"]
            H_FORM["AMAT = Tc + (1 - H) &times; Tmm = Tc + m &times; Tmm"]
            H_STEP1 --> H_STEP2 --> H_FORM
        end
        subgraph SimultaneousModel["2. Simultaneous / Parallel Access Model"]
            direction TB
            S_STEP1["CPU initiates Cache & Memory access simultaneously"]
            S_STEP2["If Hit: Data taken from Cache at Tc, Memory aborts.<br/>If Miss: Data taken from Memory at Tmm"]
            S_FORM["AMAT = H &times; Tc + (1 - H) &times; Tmm"]
            S_STEP1 --> S_STEP2 --> S_FORM
        end
    end
```

#### 1. Hierarchical (Serial) Access Model
In modern microprocessors, the cache is always searched first to minimize memory bus contention and power dissipation:
- On a hit: Access time is $T_C$.
- On a miss: The cache is checked first ($T_C$), a miss is declared, and the block is fetched from main memory ($T_{\text{MM}}$). Total miss latency is $T_C + T_{\text{MM}}$.

$$ \text{AMAT} = H \cdot T_C + (1 - H) \cdot (T_C + T_{\text{MM}}) $$

$$ \boxed{\text{AMAT} = T_C + (1 - H) \cdot T_{\text{MM}} = T_C + m \cdot T_{\text{MM}}} $$

where $m = 1 - H$ is the miss rate.

#### 2. Simultaneous (Parallel) Access Model
In older or specialized architectures, the CPU presents the physical address to both the cache controller and the main memory controller concurrently. If the cache hits, the memory bus cycle is aborted.
- On a hit: Latency is $T_C$.
- On a miss: Latency is $T_{\text{MM}}$ (the memory access was already underway).

$$ \boxed{\text{AMAT} = H \cdot T_C + (1 - H) \cdot T_{\text{MM}}} $$

!!! warning "⚠️ Exam Precision: Distinguishing Access Models"
    Unless a problem statement explicitly mentions "simultaneous access", "overlapped access", or "memory and cache accessed in parallel", **always apply the Hierarchical Access Model**:
    
    $$ \text{AMAT} = T_C + m \cdot T_{\text{MM}} $$

---

### 6.2 Multi-Level Cache Systems (L1, L2, L3, Main Memory)

To further bridge the speed gap, modern microprocessors deploy multi-level on-chip caches:
- **Level 1 (L1)**: Smallest, fastest ($1\text{--}4\text{ cycles}$), split into independent L1 Instruction (L1-I) and L1 Data (L1-D) caches.
- **Level 2 (L2)**: Larger ($256\text{ KB}\text{--}1\text{ MB}$ per core), moderate latency ($10\text{--}15\text{ cycles}$), unified.
- **Level 3 (L3)**: Very large ($8\text{--}64\text{ MB}$ shared across all cores), higher latency ($30\text{--}60\text{ cycles}$).

```mermaid
flowchart TD
    direction TB
    subgraph MultiLevelHier["Three-Level Cache Hierarchy Data Flow"]
        direction TB
        CORE["CPU Execution Core"] -->|"L1 Access (T_L1)"| L1["L1 Cache (Hit Rate: h1)"]
        L1 -->|"L1 Miss (m_L1)"| L2["L2 Cache (Local Hit Rate: h2)"]
        L2 -->|"L2 Miss (m_L2_local)"| L3["L3 Cache (Local Hit Rate: h3)"]
        L3 -->|"L3 Miss (m_L3_local)"| DRAM["Main Memory (DRAM) (Latency: T_MM)"]
    end
```

#### 1. Local vs. Global Hit and Miss Rates

In a multi-level hierarchy, miss rates must be carefully distinguished based on their reference denominator:

- **Local Miss Rate of L1 ($m_1$)**:
  Fraction of total CPU memory references that miss in L1:
  
$$ m_1 = 1 - h_1 = \frac{\text{L1 Misses}}{\text{Total CPU References}} $$

- **Local Miss Rate of L2 ($m_{2\_\text{local}}$)**:
  Fraction of references arriving at L2 (i.e. L1 misses) that miss in L2:
  
$$ m_{2\_\text{local}} = 1 - h_{2\_\text{local}} = \frac{\text{L2 Misses}}{\text{L1 Misses}} $$

- **Global Miss Rate of L2 ($m_{2\_\text{global}}$)**:
  Fraction of total CPU references that miss in both L1 and L2, escaping to L3 or Main Memory:
  
$$ m_{2\_\text{global}} = \frac{\text{L2 Misses}}{\text{Total CPU References}} = \left(\frac{\text{L1 Misses}}{\text{Total CPU References}}\right) \times \left(\frac{\text{L2 Misses}}{\text{L1 Misses}}\right) $$
  
$$ \boxed{m_{2\_\text{global}} = m_1 \times m_{2\_\text{local}} = (1 - h_1) \cdot (1 - h_{2\_\text{local}})} $$

- **Global Miss Rate of L3 ($m_{3\_\text{global}}$)**:
  
$$ \boxed{m_{3\_\text{global}} = m_1 \times m_{2\_\text{local}} \times m_{3\_\text{local}}} $$

#### 2. Hierarchical Multi-Level AMAT Derivations

For a two-level cache system (L1, L2, Main Memory):
- The CPU accesses L1 with latency $T_{L1}$.
- A fraction $m_1 = (1 - h_1)$ misses in L1 and accesses L2 with latency $T_{L2}$.
- A fraction $m_{2\_\text{local}} = (1 - h_{2\_\text{local}})$ of those misses also miss in L2, accessing Main Memory with latency $T_{\text{MM}}$.

The recursive hierarchical formula is:

$$ \text{AMAT} = T_{L1} + m_1 \Big[ T_{L2} + m_{2\_\text{local}} \cdot T_{\text{MM}} \Big] $$

Expanding by distributing $m_1$:

$$ \boxed{\text{AMAT} = T_{L1} + m_1 \cdot T_{L2} + m_{2\_\text{global}} \cdot T_{\text{MM}}} $$

For a three-level cache system (L1, L2, L3, Main Memory):

$$ \boxed{\text{AMAT} = T_{L1} + m_1 \cdot T_{L2} + m_{2\_\text{global}} \cdot T_{L3} + m_{3\_\text{global}} \cdot T_{\text{MM}}} $$

---

### 6.3 Multi-Level Inclusion Properties

In a multi-level cache hierarchy, the relationship between data resident in lower levels (L1) and higher levels (L2/L3) is governed by one of three **Inclusion Policies**:

```mermaid
flowchart TD
    direction TB
    subgraph InclusionTaxonomy["Multi-Level Inclusion Policies"]
        direction TB
        subgraph Inclusive["1. Strict Inclusion (L1 &sub; L2)"]
            direction TB
            I_DEF["Every block in L1 must also reside in L2.<br/>Eviction from L2 forces Invalidation in L1 (Back-invalidation).<br/>Redundant storage, but simplifies multiprocessor snoop coherence."]
        end
        subgraph Exclusive["2. Strict Exclusion (L1 &cap; L2 = &empty;)"]
            direction TB
            E_DEF["A block resides in L1 OR L2, never both simultaneously.<br/>L1 Miss + L2 Hit &rarr; Blocks are swapped!<br/>Maximizes aggregate on-chip cache capacity."]
        end
        subgraph NINE["3. Non-Inclusive Non-Exclusive (NINE)"]
            direction TB
            N_DEF["L1 and L2 act independently.<br/>A block in L1 may or may not reside in L2.<br/>Modern industry standard (Intel Core, ARM Cortex)."]
        end
    end
```

1. **Strict Inclusion ($L1 \subset L2 \subset L3$)**:
   - Simplifies cache coherence: External snoops from other cores check only the shared L3/L2 cache; if absent, the line is guaranteed absent from private L1 caches.
   - Disadvantage: If L2 evicts a block due to a conflict miss, it must send an **invalidation probe (back-invalidation)** to force L1 to discard the line, even if L1 is actively using it.

2. **Strict Exclusion ($L1 \cap L2 = \emptyset$)**:
   - The aggregate cache capacity is the strict sum of all levels: $C_{\text{total}} = C_{L1} + C_{L2}$.
   - On an L1 miss that hits in L2, the requested block is transferred to L1, and the evicted L1 block is written into L2—an operation termed a **Swap**.

3. **Non-Inclusive Non-Exclusive (NINE)**:
   - Neither inclusion nor exclusion is enforced. An L2 eviction does not force an L1 eviction.

---

### 6.4 Impact on Processor Execution & CPI

The degradation in microprocessor performance caused by cache misses is quantified through the **Memory Stall CPI**:

$$ CPI_{\text{effective}} = CPI_{\text{base}} + \text{Memory Stall Cycles per Instruction} $$

Let:
- $N_{\text{mem}} / I$: Average number of memory access references per instruction (e.g., $1.0\text{ fetch} + 0.30\text{ data} = 1.30\text{ accesses/instruction}$).
- $\tau$: Processor clock cycle duration.

$$ \text{Memory Stall CPI} = \left( \frac{\text{Memory References}}{\text{Instruction}} \right) \times \sum_{i} \Big( m_{i\_\text{global}} \times \text{Miss Penalty}_i \text{ in Cycles} \Big) $$

$$ \boxed{\text{Total Execution Time} = (\text{Instruction Count}) \times CPI_{\text{effective}} \times \tau} $$

---

## 7. Comprehensive Step-by-Step Worked GATE PYQs

The following section breaks down authentic recent GATE examination questions and benchmark problem archetypes, covering bit splitting, directory overhead, multi-level AMAT, replacement traces, and loop order analysis.

---

### Problem 1: Advanced Set-Associative Bit Split with Word-Addressable Memory

???+ example "GATE 2024 / 2025 Archetype: Word-Addressable 4-Way Set Associative Cache"
    A computer system features a main memory of $128\text{ MB}$. The memory is **word-addressable**, where each memory word is $32\text{ bits}$ ($4\text{ bytes}$).
    The system utilizes an on-chip $32\text{ KB}$ 4-way set associative data cache with a block size of $64\text{ bytes}$.
    
    1. Determine the total number of bits in the physical memory address bus.
    2. Determine the exact bit allocation for the Tag, Set Index, and Word Offset fields.
    3. Determine the hex set index and tag for physical word address `0x00A3C5B`.

    **Detailed Step-by-Step Solution**:
    
    **Step 1: Determine Physical Address Bus Width ($m$)**
    - Total main memory capacity $= 128\text{ MB} = 128 \times 2^{20}\text{ bytes} = 2^{27}\text{ bytes}$.
    - Word size $W = 32\text{ bits} = 4\text{ bytes} = 2^2\text{ bytes}$.
    - Total addressable words in main memory:
    
    $$ N_{\text{words}} = \frac{128\text{ MB}}{4\text{ bytes/word}} = \frac{2^{27}}{2^2} = 2^{25} \text{ words} $$
    
    - Because memory is word-addressable, the physical address identifies unique words:
    
    $$ m = \log_2(N_{\text{words}}) = \log_2(2^{25}) = \mathbf{25 \text{ bits}} $$
    
    **Step 2: Calculate Field Bit Allocations**
    - Block size $B = 64\text{ bytes}$.
    - Number of words per block:
    
    $$ W_{\text{block}} = \frac{64\text{ bytes}}{4\text{ bytes/word}} = 16 \text{ words} = 2^4 \text{ words} $$
    
    - Word Offset bits ($w$):
    
    $$ w = \log_2(16) = \mathbf{4 \text{ bits}} $$
    
    - Cache data capacity $C = 32\text{ KB} = 32,768\text{ bytes}$.
    - Total cache lines:
    
    $$ N_{\text{lines}} = \frac{C}{B} = \frac{32\text{ KB}}{64\text{ bytes}} = \frac{32 \times 1024}{64} = 512 \text{ lines} $$
    
    - Associativity $k = 4$ (4 lines per set).
    - Total number of sets ($S$):
    
    $$ S = \frac{N_{\text{lines}}}{k} = \frac{512}{4} = 128 \text{ sets} = 2^7 \text{ sets} $$
    
    - Set Index bits ($s$):
    
    $$ s = \log_2(S) = \log_2(128) = \mathbf{7 \text{ bits}} $$
    
    - Tag bits ($t$):
    
    $$ t = m - (s + w) = 25 - (7 + 4) = 25 - 11 = \mathbf{14 \text{ bits}} $$
    
    | Field Name | Bit Width | Bit Range in Address |
    | :--- | :---: | :---: |
    | **Tag Field** | $14\text{ bits}$ | Bits $[24 \dots 11]$ |
    | **Set Index Field** | $7\text{ bits}$ | Bits $[10 \dots 4]$ |
    | **Word Offset Field** | $4\text{ bits}$ | Bits $[3 \dots 0]$ |
    | **Total Address** | $\mathbf{25\text{ bits}}$ | Bits $[24 \dots 0]$ |
    
    **Step 3: Decode Physical Address `0x00A3C5B`**
    - Convert hex to 25-bit binary:
      - `0` $= 0000$, `0` $= 0000$, `A` $= 1010$, `3` $= 0011$, `C` $= 1100$, `5` $= 0101$, `B` $= 1011$.
      - Truncating to 25 bits: `0 1010 0011 1100 0101 1011`
      - Grouping:
        - Word Offset (lower 4 bits): `1011` ($= 11_{10} = \text{Word 11}$)
        - Set Index (next 7 bits): `100 0101` ($= 69_{10} = \text{0x45} = \text{Set 69}$)
        - Tag Field (remaining 14 bits): `00 1010 0011 1100` ($= \text{0x0A3C}$)
    
    **Final Result**:
    - Physical Address: $25\text{ bits}$.
    - Split: Tag $= 14\text{ bits}$, Set Index $= 7\text{ bits}$, Word Offset $= 4\text{ bits}$.
    - Address `0x00A3C5B` maps to **Set 69** with Tag **`0x0A3C`**.

---

### Problem 2: Cache Tag Directory Memory Overhead Calculation

???+ example "GATE 2024 CS1 Q.22 / Benchmark Archetype: Tag Directory Sizing"
    A 4-way set associative cache has a data payload capacity of $64\text{ KB}$ with a line size of $32\text{ bytes}$ on a 32-bit byte-addressable physical architecture.
    The cache utilizes a **Write-Back** policy and implements a counter-based **LRU** replacement algorithm.
    Each directory entry must include:
    - Address Tag bits
    - 1 Valid bit
    - 1 Dirty bit
    - Necessary LRU replacement bits
    
    1. Calculate the number of tag bits per line.
    2. Calculate the total size of the Tag Directory in bits and in bytes.
    3. Calculate the percentage overhead of the directory relative to the data store.

    **Detailed Step-by-Step Solution**:
    
    **Step 1: Calculate Address Bit Partitioning**
    - Physical address width $m = 32\text{ bits}$.
    - Block size $B = 32\text{ bytes} = 2^5\text{ bytes} \implies w = \log_2(32) = 5\text{ bits}$.
    - Total lines $N = \frac{C}{B} = \frac{64 \times 1024\text{ bytes}}{32\text{ bytes}} = 2048\text{ lines}$.
    - Associativity $k = 4 \implies a = \log_2(4) = 2\text{ bits}$.
    - Total sets:
    
    $$ S = \frac{N}{k} = \frac{2048}{4} = 512 \text{ sets} = 2^9 \text{ sets} \implies s = 9 \text{ bits} $$
    
    - Tag bits per line:
    
    $$ t = m - (s + w) = 32 - (9 + 5) = 32 - 14 = \mathbf{18 \text{ bits}} $$
    
    **Step 2: Determine Metadata Bits per Line ($L_{\text{entry}}$)**
    - Tag bits $= 18\text{ bits}$.
    - Valid bit $= 1\text{ bit}$.
    - Dirty bit $= 1\text{ bit}$ (mandatory for Write-Back).
    - LRU bits: For a 4-way set associative cache ($k = 4$), tracking 4 states requires:
    
    $$ R_{\text{LRU}} = \lceil \log_2(k) \rceil = \lceil \log_2(4) \rceil = 2 \text{ bits per line} $$
    
    - Total bits per directory entry:
    
    $$ L_{\text{entry}} = 18\text{ (Tag)} + 1\text{ (Valid)} + 1\text{ (Dirty)} + 2\text{ (LRU)} = \mathbf{22 \text{ bits}} $$
    
    **Step 3: Total Tag Directory Storage Capacity**
    - The cache contains $N = 2048$ lines:
    
    $$ S_{\text{dir}} = N \times L_{\text{entry}} = 2048 \times 22 \text{ bits} = \mathbf{45,056 \text{ bits}} $$
    
    - Converting to bytes:
    
    $$ S_{\text{dir (Bytes)}} = \frac{45,056 \text{ bits}}{8 \text{ bits/byte}} = \mathbf{5,632 \text{ Bytes}} = \mathbf{5.50 \text{ KB}} $$
    
    **Step 4: Percentage Overhead Calculation**
    - Data store capacity $S_{\text{data}} = 64\text{ KB} = 65,536\text{ bytes} = 524,288\text{ bits}$.
    
    $$ \eta_{\text{overhead}} = \left(\frac{5,632\text{ B}}{65,536\text{ B}}\right) \times 100\% = \mathbf{8.59\%} $$

---

### Problem 3: Multi-Level AMAT with Mixed Local/Global Miss Rates

???+ example "GATE 2026 Prediction / GATE 2022 Archetype: Multi-Level Hierarchy Performance"
    A processor operates at a clock frequency of $2.5\text{ GHz}$ ($\tau = 0.4\text{ ns}$). It features a two-level cache hierarchy:
    - **L1 Cache**: Access time $T_{L1} = 1\text{ clock cycle}$ ($0.4\text{ ns}$), local hit rate $h_1 = 0.92$.
    - **L2 Cache**: Access time $T_{L2} = 6\text{ clock cycles}$ ($2.4\text{ ns}$), local hit rate $h_{2\_\text{local}} = 0.75$.
    - **Main Memory**: Access latency $T_{\text{MM}} = 80\text{ ns}$ ($200\text{ clock cycles}$).
    
    1. Calculate the global miss rate of the L2 cache ($m_{2\_\text{global}}$).
    2. Calculate the Average Memory Access Time (AMAT) of the processor in nanoseconds.
    3. Express the AMAT in CPU clock cycles.
    4. If the L2 cache is redesigned to increase its local hit rate to $0.90$, calculate the percentage improvement in AMAT.

    **Detailed Step-by-Step Solution**:
    
    **Step 1: Calculate Global Miss Rate of L2**
    - L1 local miss rate:
    
    $$ m_1 = 1 - h_1 = 1 - 0.92 = 0.08 $$
    
    - L2 local miss rate:
    
    $$ m_{2\_\text{local}} = 1 - h_{2\_\text{local}} = 1 - 0.75 = 0.25 $$
    
    - Global miss rate of L2:
    
    $$ m_{2\_\text{global}} = m_1 \times m_{2\_\text{local}} = 0.08 \times 0.25 = \mathbf{0.02} \quad (2.0\%) $$
    
    **Step 2: Calculate AMAT in Nanoseconds**
    Using the standard hierarchical multi-level formula:
    
    $$ \text{AMAT} = T_{L1} + m_1 \cdot T_{L2} + m_{2\_\text{global}} \cdot T_{\text{MM}} $$
    
    Substitute the known values:
    
    $$ \text{AMAT} = 0.4\text{ ns} + (0.08 \times 2.4\text{ ns}) + (0.02 \times 80\text{ ns}) $$
    
    $$ \text{AMAT} = 0.4\text{ ns} + 0.192\text{ ns} + 1.60\text{ ns} = \mathbf{2.192 \text{ ns}} $$
    
    **Step 3: Convert AMAT to Clock Cycles**
    
    $$ \text{AMAT (Cycles)} = \frac{\text{AMAT}}{\tau} = \frac{2.192\text{ ns}}{0.4\text{ ns/cycle}} = \mathbf{5.48 \text{ cycles}} $$
    
    **Step 4: Performance Impact of Upgraded L2 Cache**
    - New $h_{2\_\text{local}} = 0.90 \implies m_{2\_\text{local}} = 0.10$.
    - New global miss rate:
    
    $$ m'_{2\_\text{global}} = 0.08 \times 0.10 = 0.008 \quad (0.8\%) $$
    
    - Recalculate AMAT:
    
    $$ \text{AMAT}' = 0.4\text{ ns} + (0.08 \times 2.4\text{ ns}) + (0.008 \times 80\text{ ns}) $$
    
    $$ \text{AMAT}' = 0.4\text{ ns} + 0.192\text{ ns} + 0.64\text{ ns} = \mathbf{1.232 \text{ ns}} $$
    
    - Percentage improvement in AMAT:
    
    $$ \Delta\% = \left(\frac{2.192 - 1.232}{2.192}\right) \times 100\% = \left(\frac{0.96}{2.192}\right) \times 100\% = \mathbf{43.79\%} $$
    
    Improving the L2 local hit rate from $75\%$ to $90\%$ slashes the average memory latency by $43.79\%$ because it halves the number of trips to main memory!

---

### Problem 4: Detailed Memory Access Sequence & Block Hit/Miss Simulation

???+ example "GATE 2023 / 2021 Archetype: Set Associative Trace Simulation (LRU vs FIFO)"
    Consider a 2-way set associative cache with a total of $4$ sets (Set 0, Set 1, Set 2, Set 3), initially empty.
    The cache uses a block size of $16\text{ bytes}$.
    A program references the following sequence of decimal memory block addresses:
    
    $$ \langle 0, 4, 8, 2, 0, 6, 8, 4, 2, 6 \rangle $$
    
    1. Determine the number of hits and misses under the **LRU** replacement policy.
    2. Determine the number of hits and misses under the **FIFO** replacement policy.
    3. State which policy performs better on this access stream.

    **Detailed Step-by-Step Solution**:
    
    **Step 1: Map Blocks to Sets**
    The mapping function is $\text{Set Index} = (\text{Block Number}) \bmod 4$:
    - Block $0 \implies 0 \bmod 4 = \text{Set 0}$
    - Block $4 \implies 4 \bmod 4 = \text{Set 0}$
    - Block $8 \implies 8 \bmod 4 = \text{Set 0}$
    - Block $2 \implies 2 \bmod 4 = \text{Set 2}$
    - Block $6 \implies 6 \bmod 4 = \text{Set 2}$
    
    Notice that blocks $\{0, 4, 8\}$ contend exclusively for **Set 0**, while blocks $\{2, 6\}$ contend for **Set 2**. Sets 1 and 3 remain completely idle.
    
    **Step 2: Trace Under LRU Replacement Policy**
    Each set has 2 ways ($k = 2$). Under LRU, when a hit occurs, the hit block moves to the MRU position. On a miss when full, the LRU block is evicted.

    $$
    \begin{array}{|c|c|c|l|c|}
    \hline
    \text{Step} & \text{Block} & \text{Target Set} & \text{Set State [Way 0, Way 1] (LRU } \to \text{ MRU)} & \text{Result} \\
    \hline
    1 & 0 & \text{Set 0} & [0, -] & \text{MISS (Cold)} \\
    2 & 4 & \text{Set 0} & [0, 4] & \text{MISS (Cold)} \\
    3 & 8 & \text{Set 0} & [4, 8] \quad (\text{0 evicted}) & \text{MISS (Conflict)} \\
    4 & 2 & \text{Set 2} & [2, -] & \text{MISS (Cold)} \\
    5 & 0 & \text{Set 0} & [8, 0] \quad (\text{4 evicted}) & \text{MISS (Conflict)} \\
    6 & 6 & \text{Set 2} & [2, 6] & \text{MISS (Cold)} \\
    7 & 8 & \text{Set 0} & [0, 8] \quad (\text{8 was present! Moved to MRU}) & \mathbf{HIT} \\
    8 & 4 & \text{Set 0} & [8, 4] \quad (\text{0 evicted}) & \text{MISS (Conflict)} \\
    9 & 2 & \text{Set 2} & [6, 2] \quad (\text{2 was present! Moved to MRU}) & \mathbf{HIT} \\
    10 & 6 & \text{Set 2} & [2, 6] \quad (\text{6 was present! Moved to MRU}) & \mathbf{HIT} \\
    \hline
    \end{array}
    $$
    
    - **Total References**: $10$
    - **LRU Hits**: $3$ (Steps 7, 9, 10)
    - **LRU Misses**: $7$ (Cold: 4, Conflict: 3)
    - **LRU Hit Ratio**: $3 / 10 = \mathbf{30\%}$
    
    **Step 3: Trace Under FIFO Replacement Policy**
    Under FIFO, hits do NOT alter the queue order. The oldest loaded block is strictly evicted first.

    $$
    \begin{array}{|c|c|c|l|c|}
    \hline
    \text{Step} & \text{Block} & \text{Target Set} & \text{Set State [Oldest, Newest]} & \text{Result} \\
    \hline
    1 & 0 & \text{Set 0} & [0, -] & \text{MISS (Cold)} \\
    2 & 4 & \text{Set 0} & [0, 4] & \text{MISS (Cold)} \\
    3 & 8 & \text{Set 0} & [4, 8] \quad (\text{0 evicted}) & \text{MISS (Conflict)} \\
    4 & 2 & \text{Set 2} & [2, -] & \text{MISS (Cold)} \\
    5 & 0 & \text{Set 0} & [8, 0] \quad (\text{4 evicted}) & \text{MISS (Conflict)} \\
    6 & 6 & \text{Set 2} & [2, 6] & \text{MISS (Cold)} \\
    7 & 8 & \text{Set 0} & [8, 0] \quad (\text{Hit! FIFO order unchanged}) & \mathbf{HIT} \\
    8 & 4 & \text{Set 0} & [0, 4] \quad (\text{8 was oldest & evicted!}) & \text{MISS (Conflict)} \\
    9 & 2 & \text{Set 2} & [2, 6] \quad (\text{Hit! FIFO order unchanged}) & \mathbf{HIT} \\
    10 & 6 & \text{Set 2} & [2, 6] \quad (\text{Hit! FIFO order unchanged}) & \mathbf{HIT} \\
    \hline
    \end{array}
    $$
    
    - **Total References**: $10$
    - **FIFO Hits**: $3$ (Steps 7, 9, 10)
    - **FIFO Misses**: $7$
    - **FIFO Hit Ratio**: $3 / 10 = \mathbf{30\%}$
    
    **Analysis**: On this specific trace, LRU and FIFO both produce 3 hits and 7 misses ($30\%$ hit rate), though their internal state divergence at Step 8 illustrates why LRU generally outperforms FIFO over longer streams.

---

### Problem 5: Write-Back vs. Write-Through Bus Traffic & Eviction Penalty

???+ example "GATE 2020 / 2018 Archetype: Write Policy Bus Traffic Quantification"
    A program executes $100,000$ memory references, of which $75\%$ are reads and $25\%$ are writes.
    The processor features an L1 data cache with a miss rate $m = 0.05$ ($5\%$) for reads and writes.
    The cache block size is $32\text{ bytes}$, and a word is $4\text{ bytes}$.
    
    - **System A**: Implements **Write-Through with No-Write-Allocate**.
    - **System B**: Implements **Write-Back with Write-Allocate**, where empirical profiling indicates that $30\%$ of all evicted lines are dirty ($P_{\text{dirty}} = 0.30$).
    
    1. Calculate the total memory bus traffic generated by System A in bytes.
    2. Calculate the total memory bus traffic generated by System B in bytes.
    3. Calculate the percentage reduction in memory bus traffic delivered by Write-Back.

    **Detailed Step-by-Step Solution**:
    
    **Step 1: Bus Traffic for System A (Write-Through + No-Write-Allocate)**
    - Total references $I = 100,000$.
    - Total read references: $I_{\text{read}} = 0.75 \times 100,000 = 75,000$.
    - Total write references: $I_{\text{write}} = 0.25 \times 100,000 = 25,000$.
    - In System A:
      - Read misses fetch a full $32$-byte block:
      
    $$ \text{Read Misses} = 75,000 \times 0.05 = 3,750 \text{ misses} $$
      
    $$ \text{Read Fetch Traffic} = 3,750 \times 32\text{ bytes} = 120,000 \text{ bytes} $$
      
      - Because No-Write-Allocate is used, write misses do not fetch blocks.
      - However, **every write reference** updates main memory with a $4$-byte word:
      
    $$ \text{Write Traffic} = 25,000 \times 4\text{ bytes} = 100,000 \text{ bytes} $$
      
      - Total bus traffic for System A:
      
    $$ \text{Traffic}_A = 120,000 + 100,000 = \mathbf{220,000 \text{ Bytes}} = \mathbf{220 \text{ KB}} $$
    
    **Step 2: Bus Traffic for System B (Write-Back + Write-Allocate)**
    - In System B, both read misses and write misses fetch full $32$-byte blocks:
    
    $$ \text{Total Misses} = 100,000 \times 0.05 = 5,000 \text{ misses} $$
    
    $$ \text{Block Fetch Traffic} = 5,000 \times 32\text{ bytes} = 160,000 \text{ bytes} $$
    
    - Writeback traffic: Each miss evicts an existing block. A fraction $P_{\text{dirty}} = 0.30$ of evictions is dirty and must be written back to main memory as a $32$-byte block:
    
    $$ \text{Dirty Writeback Traffic} = 5,000 \times 0.30 \times 32\text{ bytes} = 48,000 \text{ bytes} $$
    
    - Total bus traffic for System B:
    
    $$ \text{Traffic}_B = 160,000 + 48,000 = \mathbf{208,000 \text{ Bytes}} = \mathbf{208 \text{ KB}} $$
    
    **Step 3: Percentage Reduction in Bus Traffic**
    
    $$ \text{Reduction} = \left(\frac{220,000 - 208,000}{220,000}\right) \times 100\% = \left(\frac{12,000}{220,000}\right) \times 100\% = \mathbf{5.45\%} $$
    
    Notice that if write frequency increases to $40\%$ (common in scientific compute workloads), the bandwidth savings of Write-Back exceed $35\%$!

---

### Problem 6: 2D Matrix Loop Order Performance Analysis

???+ example "GATE 2019 / 2016 Archetype: Matrix Stride Cache Hit Ratio"
    A processor features a direct-mapped cache of size $4\text{ KB}$ with a block size of $32\text{ bytes}$.
    A program initializes a 2D integer array `int A[64][64];` where each integer occupies $4\text{ bytes}$.
    The array is stored in Row-Major order starting at physical address `0x0000`.
    Assume the cache is initially empty (cold), and ignore all instruction fetches and loop variable accesses.
    
    Evaluate the total number of cache misses and final hit ratio for:
    - **Loop 1 (Row-Major Order)**:
      ```c
      for (int i = 0; i < 64; i++)
          for (int j = 0; j < 64; j++)
              A[i][j] = 0;
      ```
    - **Loop 2 (Column-Major Order)**:
      ```c
      for (int j = 0; j < 64; j++)
          for (int i = 0; i < 64; i++)
              A[i][j] = 0;
      ```

    **Detailed Step-by-Step Solution**:
    
    **Step 1: Characterize Array & Cache Parameters**
    - Array dimensions: $64 \times 64 = 4096 \text{ integers}$.
    - Total array size: $4096 \times 4\text{ bytes} = 16,384\text{ bytes} = 16\text{ KB}$.
    - Cache capacity: $C = 4\text{ KB} = 4096\text{ bytes}$.
    - Block size: $B = 32\text{ bytes} \implies \frac{32}{4} = 8 \text{ integers per block}$.
    - Number of cache lines: $N = \frac{4\text{ KB}}{32\text{ B}} = 128 \text{ lines}$.
    - Notice that Array Size ($16\text{ KB}$) is exactly $4\times$ larger than Cache Capacity ($4\text{ KB}$).
    
    **Step 2: Analyze Loop 1 (Row-Major Access)**
    - Memory addresses are accessed sequentially:
      `&A[0][0], &A[0][1], &A[0][2], ...`
    - Step 1: `A[0][0]` misses. Block containing `A[0][0..7]` (8 integers) is fetched.
    - Steps 2–8: `A[0][1..7]` hit in cache.
    - Step 9: `A[0][8]` misses. Block containing `A[0][8..15]` is fetched.
    - Pattern repeats across the entire array.
    - Each 8-element block incurs exactly $1$ compulsory miss and $7$ hits.
    
    $$ \text{Total Misses}_{\text{Loop 1}} = \frac{4096 \text{ elements}}{8 \text{ elements/block}} = \mathbf{512 \text{ misses}} $$
    
    $$ \text{Total Hits}_{\text{Loop 1}} = 4096 - 512 = 3584 \text{ hits} $$
    
    $$ \text{Hit Ratio}_{\text{Loop 1}} = \frac{3584}{4096} = \frac{7}{8} = \mathbf{87.5\%} $$
    
    **Step 3: Analyze Loop 2 (Column-Major Access)**
    - Consecutive accesses are separated by a stride of one entire row:
    
    $$ \text{Stride} = 64 \text{ elements} \times 4\text{ bytes} = 256 \text{ bytes} $$
    
    - In terms of cache lines:
    
    $$ \text{Stride in Lines} = \frac{256\text{ bytes}}{32\text{ bytes/line}} = 8 \text{ lines} $$
    
    - Access sequence for $j = 0$:
      - $i = 0$: `A[0][0]` maps to Line $0 \bmod 128 = 0$. (Miss)
      - $i = 1$: `A[1][0]` maps to Line $(0 + 8) \bmod 128 = 8$. (Miss)
      - $i = 2$: `A[2][0]` maps to Line $(8 + 8) \bmod 128 = 16$. (Miss)
      - $i = 16$: Line index is $(16 \times 8) \bmod 128 = 128 \bmod 128 = 0$!
    - After only 16 outer iterations, addresses wrap around and collide on the exact same cache lines!
    - Since $i$ iterates from $0$ to $63$, row $i = 16$ evicts row $0$, row $i = 17$ evicts row $1$, etc.
    - By the time outer loop moves to $j = 1$ (which attempts to access `A[0][1]`), the line containing `A[0][0..7]` has long since been evicted!
    - Consequently, **every single access in Loop 2 results in a cache miss**!
    
    $$ \text{Total Misses}_{\text{Loop 2}} = \mathbf{4096 \text{ misses}} $$
    
    $$ \text{Total Hits}_{\text{Loop 2}} = \mathbf{0 \text{ hits}} $$
    
    $$ \text{Hit Ratio}_{\text{Loop 2}} = \mathbf{0.0\%} $$
    
    Loop 1 completes with an $87.5\%$ hit rate, whereas Loop 2 experiences complete cache thrashing ($0\%$ hit rate), executing roughly $10\times$ slower on physical hardware!

---

## 8. Master Formula Cheat Sheet & Golden Mental Shortcuts

### 8.1 Master Mathematical Formula Reference

| Architectural Concept | Mathematical Formulation | Variable Key |
| :--- | :--- | :--- |
| **Address Conservation** | $m = t + s + w$ | $m$: Physical bits, $t$: Tag, $s$: Set index, $w$: Offset |
| **Block Offset Bits** | $w = \log_2(B)$ | $B$: Block size in bytes |
| **Direct-Mapped Index** | $r = \log_2(N) = \log_2(C / B)$ | $C$: Capacity, $N$: Total lines |
| **Direct-Mapped Tag** | $t = m - \log_2(C)$ | Independent of block size $B$ |
| **$k$-Way Set Index** | $s = \log_2(S) = \log_2\left(\frac{C}{k \cdot B}\right)$ | $S$: Set count, $k$: Associativity |
| **$k$-Way Tag Bits** | $t = m - \log_2\left(\frac{C}{k}\right)$ | Depends only on $m, C,$ and $k$ |
| **Tag Directory Bits** | $S_{\text{dir}} = N \cdot [t + 1_{\text{valid}} + 1_{\text{dirty}} + R_{\text{repl}}]$ | $N = C/B$ lines |
| **Tree-PLRU Bits** | $R_{\text{tree}} = k - 1 \text{ bits per set}$ | $k$: Associativity (power of 2) |
| **Hierarchical AMAT** | $\text{AMAT} = T_C + m \cdot T_{\text{MM}}$ | $T_C$: Cache latency, $m$: Miss rate |
| **Simultaneous AMAT** | $\text{AMAT} = H \cdot T_C + (1 - H) \cdot T_{\text{MM}}$ | $H$: Hit rate, $T_{\text{MM}}$: Memory latency |
| **L2 Global Miss Rate** | $m_{2\_\text{global}} = m_1 \times m_{2\_\text{local}}$ | $m_1 = 1 - h_1$ |
| **2-Level AMAT** | $\text{AMAT} = T_{L1} + m_1 T_{L2} + m_{2\_\text{global}} T_{\text{MM}}$ | Hierarchical access |
| **Write-Back Eviction**| $T_{\text{miss}} = (1 + P_{\text{dirty}}) \cdot T_{\text{block}}$ | $P_{\text{dirty}}$: Probability line is dirty |

---

### 8.2 The 5 Golden Mental Shortcuts for GATE

!!! tip "💡 Golden Shortcut 1: The Capacity Invariant for Direct-Mapped Tags"
    In any byte-addressable direct-mapped cache, the number of tag bits is strictly:
    
    $$ t = m - \log_2(C) $$
    
    If an exam question alters the block size $B$ while holding physical address $m$ and cache capacity $C$ constant, **the tag bits do not change by even a single bit!** Increasing $B$ expands the offset field by $\Delta b$ bits, but shrinks the index field by the exact same $\Delta b$ bits.

!!! tip "💡 Golden Shortcut 2: The Global Miss Rate Multiplication Rule"
    Never add local miss rates! The global miss rate of any level $L_k$ in a multi-level hierarchy is strictly the product of all preceding local miss rates:
    
    $$ m_{k\_\text{global}} = \prod_{i=1}^{k} m_{i\_\text{local}} = m_1 \times m_{2\_\text{local}} \times \dots \times m_{k\_\text{local}} $$

!!! tip "💡 Golden Shortcut 3: Memory Word Addressability Offset Shift"
    If a question specifies a **word-addressable** memory with word size $W = 2^w$ bytes, the offset bits are:
    
    $$ \text{Offset} = \log_2(B) - \log_2(W) $$
    
    Subtract $\log_2(W)$ immediately before calculating index and tag fields to avoid wasting time debugging off-by-one errors.

!!! tip "💡 Golden Shortcut 4: Modulo Conflict Thrashing Condition"
    Two physical block addresses $A_1$ and $A_2$ conflict in a $k$-way set associative cache if and only if:
    
    $$ A_1 \equiv A_2 \pmod S $$
    
    where $S = \frac{C}{k \cdot B}$. If their addresses modulo $S$ are distinct, they can never evict each other, regardless of access order or frequency.

!!! tip "💡 Golden Shortcut 5: Matrix Stride Miss Rate Rule of Thumb"
    For an $N \times N$ matrix of elements of size $E$ bytes with cache block size $B$ bytes:
    - **Row-Major Traversal (Stride = 1 Element)**:
      
    $$ \text{Miss Rate} = \frac{E}{B} $$
      
    - **Column-Major Traversal (Stride = $N$ Elements)**:
      If $N \cdot E \ge C$ (matrix row exceeds cache capacity):
      
    $$ \text{Miss Rate} = 100\% $$
      
    This rule provides an instant sanity check for all loop-order performance questions.
