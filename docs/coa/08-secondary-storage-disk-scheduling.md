# 08. Secondary Storage & Disk Scheduling

In computer organization and architecture, the **memory hierarchy** balances cost, capacity, and latency. While primary memory (SRAM caches and DRAM main memory) provides nanosecond-scale access times, it is volatile and economically constrained. **Secondary storage** provides non-volatile, high-capacity, and cost-effective persistent data retention.

For decades, the dominant secondary storage technology has been the electromechanical **Hard Disk Drive (HDD)**. Because an HDD relies on physical mechanical movement—spinning platters and moving actuator arms—its access latency is measured in **milliseconds ($\text{ms}$)**. This is five to six orders of magnitude slower than semiconductor main memory ($\approx 50\text{--}100\text{ ns}$) and CPU registers ($< 1\text{ ns}$). Consequently, optimizing disk geometry layout, access time components, and I/O head scheduling is critical to preventing the storage subsystem from stalling CPU throughput.

---

## 1. Hard Disk Physical Geometry & Architecture

A magnetic hard disk drive is an electromechanical assembly consisting of platters, recording surfaces, read/write heads, an actuator arm, a spindle motor, and an embedded disk controller.

```mermaid
flowchart TD
    direction TB
    subgraph Assembly["Hard Disk Physical Architecture"]
        direction TB
        SPINDLE["<b>Central Spindle Motor</b><br/>Rotates at constant speed (e.g., 7200 RPM)"]
        PLATTER["<b>Rigid Platters (Magnetic Media)</b><br/>Stacked vertically with 2 surfaces per platter"]
        ACTUATOR["<b>Actuator Arm Assembly (Comb)</b><br/>Moves all heads simultaneously across cylinders"]
        HEADS["<b>Read/Write Heads</b><br/>Aerodynamically fly micro-inches above surfaces"]
        SPINDLE --- PLATTER
        PLATTER --- HEADS
        ACTUATOR --- HEADS
    end
    subgraph SurfaceGeometry["Surface Recording Topology"]
        direction TB
        CYL["<b>Cylinder (3D Concept)</b><br/>All tracks at radius r across all surfaces"]
        TRACK["<b>Concentric Tracks</b><br/>Circular recording paths (Track 0 to Track T-1)"]
        SECTOR["<b>Sectors (Minimum Addressable Unit)</b><br/>Typically 512 Bytes or 4096 Bytes (4Kn)"]
        CYL --> TRACK
        TRACK --> SECTOR
    end
```

### 1.1 Physical Components Breakdown

1. **Platters and Recording Surfaces**:
   - A disk pack contains $P$ rigid, non-magnetic circular disks (aluminum alloy or ceramic glass) coated on both sides with a microscopic layer of ferromagnetic material.
   - For $P$ platters, there are up to $2P$ recording surfaces. In certain high-reliability or legacy systems, the outermost two surfaces are omitted for protective shielding ($2P - 2$ surfaces), or one surface is dedicated exclusively to servo positioning codes ($2P - 1$ surfaces). Unless stated otherwise in GATE problems, assume:

$$ \boxed{N_{\text{surfaces}} = 2 \times P} $$

2. **Read/Write Heads & Actuator Arm**:
   - Each active recording surface has a dedicated read/write electromagnetic transducer (head).
   - All heads are mechanically ganged together on a single rigid assembly called the **actuator arm** (or comb).
   - **Crucial Kinematic Property**: When the actuator moves, **all heads move together** to the exact same radial track across all surfaces. A single head cannot move independently to another track while other heads stay stationary.

3. **Tracks**:
   - Each recording surface is formatted into thousands of concentric circular rings called **tracks**.
   - Unlike optical discs (CDs/DVDs) or vinyl records which use a continuous spiral groove, magnetic hard disks use strictly **concentric, closed circular tracks**.
   - Tracks are numbered from outermost ($0$) to innermost ($T - 1$).

4. **The Cylinder Concept**:
   - A **cylinder** is defined as the set of all tracks located at the identical radial distance from the spindle across all active recording surfaces.
   - Cylinder $k$ consists of Track $k$ on Surface $0$, Track $k$ on Surface $1$, $\dots$, up to Track $k$ on Surface $(N_{\text{surfaces}} - 1)$.
   - Therefore, the number of cylinders on a disk drive is strictly equal to the number of tracks per surface:

$$ \boxed{N_{\text{cylinders}} = N_{\text{tracks/surface}}} $$

!!! tip "💡 Architectural Insight: Why Cylinders Matter"
    Moving the actuator arm mechanically to a new track takes **several milliseconds** (seek latency). Switching the electronic multiplexer from Head $i$ to Head $j$ within the same cylinder takes **nanoseconds to microseconds** (electronic switching delay $\approx 0\text{ ms}$).
    
    Therefore, operating systems and disk controllers always write multi-block files vertically across the surfaces of the **same cylinder first** before stepping the mechanical arm to an adjacent cylinder!

5. **Sectors**:
   - Each track is divided into arcs called **sectors**. A sector is the **minimum physical unit of data transfer** between the hard disk and main memory.
   - Traditional sectors store $512\text{ bytes}$ of payload data. Modern drives utilize the **Advanced Format (4Kn)** standard, storing $4096\text{ bytes}$ per sector, which reduces framing overhead and improves Error Correcting Code (ECC) efficiency.

---

### 1.2 Sector Formatting & Inter-Sector Structure

A raw physical sector contains framing and synchronization bytes in addition to user payload data:

| Field Name | Size (Typical) | Purpose |
| :--- | :---: | :--- |
| **Preamble / Sync Field** | $10\text{--}20\text{ bytes}$ | Bit synchronization pattern to lock the read channel phase-locked loop (PLL) |
| **Sector Header / ID** | $4\text{--}8\text{ bytes}$ | Contains Cylinder number, Head number, Sector ID, and Flag bits |
| **Data Payload** | $512\text{ B}$ or $4096\text{ B}$ | User data payload |
| **ECC (Error Correcting Code)** | $12\text{--}40\text{ bytes}$ | Reed-Solomon or LDPC codes to detect and correct burst read errors |
| **Inter-Sector Gap (ISG)** | Variable | Physical padding allowing controller time to process data before next sector |

The ratio of usable data capacity to total raw storage is the **formatting efficiency**:

$$ \eta_{\text{format}} = \frac{\text{Formatted Payload Capacity}}{\text{Unformatted Magnetic Capacity}} \times 100\% $$

---

### 1.3 Cylinder Skew and Sector Interleaving

Electromechanical disks employ geometric layout optimizations to eliminate rotational delays during sequential track streaming:

#### A. Sector Interleaving
Historically, disk controllers could not transfer data to host memory fast enough before the next contiguous sector passed beneath the head. If Sector $0$ was read, the controller needed time to transfer the buffer. By the time it was ready, Sector $1$ had already rotated past, forcing a full revolution wait!

To prevent this penalty, controllers mapped contiguous logical sector numbers across physical sector slots with an **interleaving factor**:
- **1:1 Interleaving (No interleaving)**: Physical sectors $0, 1, 2, 3, 4, \dots$
- **1:2 Interleaving**: Physical sectors $0, \text{gap}, 1, \text{gap}, 2, \text{gap}, \dots$
- **1:3 Interleaving**: Physical sectors $0, \text{gap}, \text{gap}, 1, \text{gap}, \text{gap}, 2, \dots$

Modern drives feature high-speed onboard track buffers (RAM caches) that allow true **1:1 interleaving** at full rotational speed.

#### B. Cylinder Skew
When a read operation streams a large continuous file across track boundaries, the read head finishes the last sector of Track $k$ on Cylinder $C$ and must step the physical actuator arm to Cylinder $C+1$.

Moving the actuator arm takes a small seek time ($t_{\text{step}} \approx 0.5\text{--}1.5\text{ ms}$). During this mechanical step, the platters continue spinning. If Sector $0$ on Cylinder $C+1$ were aligned at the exact same angular position as Sector $0$ on Cylinder $C$, Sector $0$ would rotate past the head during the step, incurring nearly a full revolution penalty!

```mermaid
flowchart TD
    direction TB
    subgraph WithoutSkew["Without Cylinder Skew (Rotational Penalty)"]
        direction TB
        W1["Finish Track k, Sector Max"] --> W2["Step Head to Cylinder C+1<br/>(Takes 1 ms seek)"]
        W2 --> W3["Sector 0 already passed head!<br/>Must wait almost full revolution (~8.3 ms)"]
    end
    subgraph WithSkew["With Cylinder Skew (Optimal Streaming)"]
        direction TB
        S1["Finish Track k, Sector Max"] --> S2["Step Head to Cylinder C+1<br/>(Takes 1 ms seek)"]
        S2 --> S3["Sector 0 on Cylinder C+1 is rotated by offset theta<br/>Sector 0 arrives exactly under head as settling finishes!"]
    end
```

**Cylinder Skew** offsets Sector $0$ on Cylinder $C+1$ by an angular distance equal to the rotational displacement during track-to-track seek time.

---

### 1.4 Constant Angular Velocity (CAV) vs. Zone Bit Recording (ZBR)

```mermaid
flowchart TD
    direction TB
    subgraph CAV_Model["Constant Angular Velocity (CAV)"]
        direction TB
        C1["Every track has identical sector count: S"]
        C2["Inner tracks have high linear bit density"]
        C3["Outer tracks waste magnetic recording space"]
        C4["Constant Data Transfer Rate across all tracks"]
    end
    subgraph ZBR_Model["Zone Bit Recording (ZBR)"]
        direction TB
        Z1["Tracks grouped into radial zones"]
        Z2["Outer zones have larger circumference -> pack more sectors"]
        Z3["Linear bit density remains uniform across platters"]
        Z4["Data Transfer Rate is significantly higher on outer tracks!"]
    end
```

1. **Constant Angular Velocity (CAV)**:
   - Traditional disks rotate at a fixed spindle speed ($N$ RPM).
   - Every track has the **exact same number of sectors** ($S$).
   - Because track circumference $C = 2\pi r$ increases linearly with radius $r$, outer tracks have lower physical recording density (bits per inch) than inner tracks.
   - Simpler controller logic, but wastes magnetic capacity on outer tracks.

2. **Multiple Zone Recording / Zone Bit Recording (ZBR)**:
   - Modern disks divide the surface into concentric radial zones (typically 10 to 30 zones).
   - Tracks in outer zones have significantly larger circumferences and are formatted with **more sectors per track** than inner zones.
   - Platters still rotate at constant RPM, meaning data passes beneath the head faster on outer tracks:

$$ \boxed{R_{\text{transfer, outer}} > R_{\text{transfer, inner}}} $$

*(Note: Unless explicitly stated as Zone Bit Recording in a GATE problem, standard GATE questions assume Constant Angular Velocity where $S$ is constant).*

---

## 2. Disk Capacity Formulas & Mathematical Formulations

The physical storage capacity of an unformatted or formatted hard disk is derived from its dimensional hierarchy:

$$ \text{Platters} \longrightarrow \text{Surfaces} \longrightarrow \text{Tracks (Cylinders)} \longrightarrow \text{Sectors} \longrightarrow \text{Bytes} $$

### 2.1 Dimensional Equations

Let:
- $P = \text{Number of platters}$
- $N_{\text{surfaces}} = \text{Number of active recording surfaces} \le 2P$
- $T = \text{Number of tracks per surface} = N_{\text{cylinders}}$
- $S = \text{Number of sectors per track}$
- $B = \text{Number of bytes per sector}$

Then:

- **Track Capacity**:

$$ \text{Capacity}_{\text{track}} = S \times B \quad [\text{bytes}] $$

- **Surface Capacity**:

$$ \text{Capacity}_{\text{surface}} = T \times S \times B \quad [\text{bytes}] $$

- **Cylinder Capacity**:

$$ \text{Capacity}_{\text{cylinder}} = N_{\text{surfaces}} \times S \times B \quad [\text{bytes}] $$

- **Total Formatted Disk Capacity**:

$$ \boxed{\text{Capacity}_{\text{total}} = N_{\text{surfaces}} \times T \times S \times B \quad [\text{bytes}]} $$

Alternatively, expressing total capacity via cylinders:

$$ \text{Capacity}_{\text{total}} = N_{\text{cylinders}} \times \text{Capacity}_{\text{cylinder}} $$

---

### 2.2 Physical Block Addressing & Bit Split

To locate any specific byte on a hard disk, the physical address is partitioned into four hierarchical coordinate fields:

$$ \langle \text{Cylinder}, \; \text{Surface / Head}, \; \text{Sector}, \; \text{Byte Offset} \rangle $$

```mermaid
flowchart TD
    direction TB
    ADDR["Physical Disk Address (N bits)"]
    C_FIELD["Cylinder Index Field<br/>Bits: ceil(log2(T))"]
    H_FIELD["Surface / Head Index Field<br/>Bits: ceil(log2(N_surfaces))"]
    S_FIELD["Sector Index Field<br/>Bits: ceil(log2(S))"]
    B_FIELD["Byte Offset Field<br/>Bits: ceil(log2(B))"]
    ADDR --> C_FIELD
    ADDR --> H_FIELD
    ADDR --> S_FIELD
    ADDR --> B_FIELD
```

The minimum number of bits required to uniquely address every byte on the disk is:

$$ \boxed{N_{\text{address\_bits}} = \lceil \log_2 T \rceil + \lceil \log_2 N_{\text{surfaces}} \rceil + \lceil \log_2 S \rceil + \lceil \log_2 B \rceil} $$

If the disk is addressed as a **block device** (addressing complete sectors rather than individual bytes, as in Logical Block Addressing / LBA):

$$ N_{\text{LBA\_bits}} = \lceil \log_2(T \times N_{\text{surfaces}} \times S) \rceil $$

---

## 3. Disk Access Time Components & Formulas

The total time required to service an I/O request to read or write a sector is composed of mechanical and electrical latencies:

$$ \boxed{T_{\text{access}} = T_{\text{seek}} + T_{\text{rot}} + T_{\text{transfer}} + T_{\text{controller}}} $$

```mermaid
flowchart TD
    direction TB
    subgraph LatencyPipeline["Total Disk Access Latency Breakdown"]
        direction TB
        SEEK["<b>1. Seek Time (T_seek)</b><br/>Mechanical arm movement to target cylinder<br/>Dominant latency (~3 - 10 ms)"]
        ROT["<b>2. Rotational Latency (T_rot)</b><br/>Platter spins desired sector under head<br/>Average = 1/2 revolution (~2 - 6 ms)"]
        TRANS["<b>3. Data Transfer Time (T_transfer)</b><br/>Magnetic flux transitions stream across head<br/>Function of track density & RPM (~0.01 - 0.5 ms)"]
        CTRL["<b>4. Controller Overhead (T_ctrl)</b><br/>Bus arbitration, decode & command processing<br/>Electronic delay (~0.1 - 0.5 ms)"]
        SEEK --> ROT --> TRANS --> CTRL
    end
```

### 3.1 Seek Time ($T_{\text{seek}}$)
- **Definition**: The time taken by the actuator arm to accelerate, travel radially across the platters, decelerate, and settle precisely on the target cylinder.
- **Components**:
  - Acceleration phase
  - Maximum velocity coasting phase
  - Deceleration phase
  - Head settling time (fine-grain positioning over track center-line)
- **Classifications**:
  - **Track-to-Track Seek ($t_{\text{adj}}$)**: Time to move to an immediately adjacent cylinder ($\approx 0.5\text{--}1.5\text{ ms}$).
  - **Full-Stroke Seek ($t_{\text{max}}$)**: Time to travel from cylinder $0$ to cylinder $T-1$ ($\approx 15\text{--}25\text{ ms}$).
  - **Average Seek Time ($T_{\text{seek}}$)**: The expected seek time across all uniformly distributed random cylinder pairs. Mathematically, for a disk with $N$ cylinders, the average distance traveled across random pairs is approximately $\frac{N}{3}$ cylinders, yielding an average seek time of roughly $\frac{1}{3} t_{\text{max}}$ (typically $4\text{--}9\text{ ms}$).

---

### 3.2 Rotational Latency ($T_{\text{rot}}$)
- **Definition**: The waiting time for the target sector to rotate underneath the read/write head after the head has arrived at the desired cylinder.
- Let the spindle rotational speed be $N$ **Rotations Per Minute (RPM)**.
- The time required for **one full revolution** ($T_{\text{rev}}$) is:

$$ T_{\text{rev}} = \frac{60}{N} \text{ seconds} = \frac{60 \times 1000}{N} \text{ ms} = \frac{60{,}000}{N} \text{ ms} $$

- **Rotational Latency Bounds**:
  - **Best Case ($T_{\text{rot, min}}$)**: $0\text{ ms}$ (The target sector happens to be exactly under the head the moment seek completes).
  - **Worst Case ($T_{\text{rot, max}}$)**: $T_{\text{rev}}$ (The target sector just passed beneath the head, requiring a full $360^\circ$ rotation).
  - **Average Rotational Latency ($T_{\text{rot, avg}}$)**: Assuming uniform random sector requests around the $360^\circ$ track perimeter:

$$ \boxed{T_{\text{rot, avg}} = \frac{T_{\text{rev}}}{2} = \frac{30}{N} \text{ seconds} = \frac{30{,}000}{N} \text{ ms}} $$

#### Standard Rotational Latency Values Reference Table

| Spindle Speed ($N$ RPM) | Full Revolution ($T_{\text{rev}}$) | Average Rotational Latency ($T_{\text{rot, avg}}$) |
| :---: | :---: | :---: |
| **3600 RPM** | $16.67\text{ ms}$ | $8.33\text{ ms}$ |
| **5400 RPM** | $11.11\text{ ms}$ | $5.56\text{ ms}$ |
| **7200 RPM** | $8.33\text{ ms}$ | $4.17\text{ ms}$ |
| **10,000 RPM** | $6.00\text{ ms}$ | $3.00\text{ ms}$ |
| **15,000 RPM** | $4.00\text{ ms}$ | $2.00\text{ ms}$ |

!!! danger "🛑 Trap Alert: Full Revolution vs. Half Revolution"
    A frequent source of errors in GATE numerical questions is using the full revolution time $T_{\text{rev}} = \frac{60}{N}$ instead of average rotational latency $T_{\text{rot}} = \frac{30}{N}$.
    
    Always read the question wording carefully:
    - If the problem asks for **Average Access Time**, use $\frac{T_{\text{rev}}}{2}$.
    - If the problem specifies **Worst-Case Access Time**, use $T_{\text{rev}}$.
    - If the problem specifies that the head must wait for sector 0 after stepping, calculate the specific angular displacement.

---

### 3.3 Data Transfer Rate & Transfer Time ($T_{\text{transfer}}$)

- **Data Transfer Rate ($R_{\text{transfer}}$)**: The sustained rate at which data bits stream off the magnetic surface as the track spins beneath the head.
- In one full revolution ($T_{\text{rev}} = \frac{60}{N}$ seconds), exactly one full track ($S \times B$ bytes) rotates under the head.
- Therefore, the raw track transfer rate is:

$$ \boxed{R_{\text{transfer}} = \frac{\text{Bytes per Track}}{T_{\text{rev}}} = (S \times B) \times \left(\frac{N}{60}\right) \quad [\text{bytes/second}]} $$

- **Transfer Time for $k$ Sectors**:
  The time required to read or write $k$ contiguous sectors on the same track is:

$$ \boxed{T_{\text{transfer}} = \frac{k}{S} \times T_{\text{rev}} = \frac{k \times B}{R_{\text{transfer}}}} $$

- Specifically, the time to transfer **one sector** ($k = 1$) is:

$$ T_{\text{sector}} = \frac{T_{\text{rev}}}{S} $$

- The time to transfer **one entire track** ($k = S$) is exactly:

$$ T_{\text{track}} = T_{\text{rev}} $$

---

### 3.4 Controller Overhead ($T_{\text{controller}}$)
- The time required for the disk controller electronics to decode the host I/O command, perform DMA bus arbitration, verify error correction polynomials, and transfer data across the SATA/SAS/PCIe interface.
- Typically $0.1\text{--}0.5\text{ ms}$. In GATE problems, unless a specific value is provided, it is assumed to be negligible ($0\text{ ms}$).

---

## 4. Sequential vs. Random Access Performance Disparity

The electromechanical nature of disk drives creates a profound performance divide between **sequential I/O** (accessing contiguous sectors) and **random I/O** (accessing scattered sectors).

### 4.1 Mathematical Comparison

Suppose we need to read a file of size $F$ bytes consisting of $k$ sectors on a disk with average seek time $T_{\text{seek}}$, average rotational latency $T_{\text{rot}}$, and sector transfer time $T_{\text{sector}} = \frac{T_{\text{rev}}}{S}$.

#### Case A: Contiguous File Allocation (Sequential Access)
The file is stored in contiguous sectors on the same cylinder.
- Requires **1 initial seek** to the track.
- Requires **1 initial rotational latency** to find the first sector.
- All $k$ sectors are streamed sequentially without additional seeks:

$$ T_{\text{sequential}} = T_{\text{seek}} + T_{\text{rot}} + (k \times T_{\text{sector}}) $$

#### Case B: Fragmented File Allocation (Pure Random Access)
The $k$ sectors are scattered randomly across different cylinders.
- Each sector requires an **independent seek**.
- Each sector requires an **independent rotational latency**.
- Each sector is transferred individually:

$$ T_{\text{random}} = k \times \Big( T_{\text{seek}} + T_{\text{rot}} + T_{\text{sector}} \Big) $$

$$ \boxed{\frac{T_{\text{random}}}{T_{\text{sequential}}} \approx \frac{k(T_{\text{seek}} + T_{\text{rot}})}{T_{\text{seek}} + T_{\text{rot}} + k \cdot T_{\text{sector}}} \gg 1} $$

For a standard $7200\text{ RPM}$ disk with $T_{\text{seek}} = 8\text{ ms}$, $T_{\text{rot}} = 4.17\text{ ms}$, reading 100 sectors sequentially takes $\approx 20\text{ ms}$, whereas reading 100 scattered sectors takes $\approx 100 \times 12.2\text{ ms} = 1220\text{ ms} = 1.22\text{ seconds}$! Random access is **over 60 times slower**.

---

## 5. Disk Scheduling Algorithms & Head Trajectory Dynamics

When multiple processes issue I/O requests concurrently, the operating system maintains an **I/O request queue** containing pending cylinder numbers.

Because seek time is the dominant bottleneck in disk access, the objective of a **Disk Scheduling Algorithm** is to:
1. Minimize total head movement (cumulative seek distance).
2. Maximize disk throughput (requests serviced per second).
3. Ensure fairness and prevent process starvation.
4. Minimize variance in request response time.

---

### 5.1 The Six Core Disk Scheduling Algorithms

#### 1. First-Come, First-Served (FCFS)
- **Policy**: Services cylinder requests strictly in chronological order of arrival.
- **Fairness**: Perfectly fair; every request is serviced in arrival order.
- **Starvation**: Zero risk of starvation.
- **Performance**: Worst-case head movement. The head swings erratically back and forth across the entire platter surface (the "elevator thrashing" effect), resulting in high average seek times.

---

#### 2. Shortest Seek Time First (SSTF)
- **Policy**: From the current head position $H$, select the pending request $R_i$ that requires the minimum head movement:

$$ R^* = \arg\min_{R_i \in \text{Queue}} |R_i - H| $$

- **Fairness**: Highly unfair. Prone to severe **starvation**.
- **The Starvation Mechanism**: If a stream of new requests keeps arriving near the current head position, the head will hover locally servicing these requests, while requests at distant cylinders may wait indefinitely!
- **Analogy**: SSTF is the disk-scheduling counterpart to Shortest Job First (SJF) in CPU scheduling.

---

#### 3. SCAN (The Elevator Algorithm)
- **Policy**: The read/write head behaves like a commercial building elevator.
  - It moves continuously in a designated direction (e.g., towards increasing cylinder numbers), servicing all pending requests along its path.
  - Upon reaching the **physical boundary of the disk** (cylinder $\text{Max} - 1$ or cylinder $0$), the head reverses direction.
  - It then sweeps in the opposite direction, servicing pending requests on the return pass.
- **Boundary Requirement**: **SCAN always travels to the absolute physical edge of the disk ($0$ or $\text{Max}-1$)** before reversing, even if no pending requests exist at the boundary!
- **Starvation**: Starvation-free; every request is serviced within at most two full sweeps.
- **Biased Wait Distribution**: SCAN favors cylinders near the reversal edges. A cylinder in the middle of the disk has a shorter average waiting time than cylinders at the extremes.

---

#### 4. C-SCAN (Circular SCAN)
- **Policy**: Designed to eliminate the unfair wait-time bias of SCAN.
  - The head sweeps in **one direction only** (e.g., inward from low to high cylinders), servicing all pending requests until it reaches the physical boundary ($\text{Max}-1$).
  - Upon reaching the boundary, the head **immediately returns to the opposite boundary (cylinder 0)** in a fast single stroke without servicing any requests during the return trip!
  - It then resumes servicing requests in the forward direction.
- **Advantage**: Provides a uniform waiting time across all cylinders by treating the cylinders as a continuous circular loop.
- **Boundary Requirement**: Travels to both extreme boundaries ($0$ and $\text{Max}-1$).

---

#### 5. LOOK
- **Policy**: A practical optimization of the standard SCAN algorithm.
  - The head sweeps in the current direction servicing pending requests.
  - Instead of traveling all the way to the physical boundary ($0$ or $\text{Max}-1$), the head **"LOOKs" ahead** in the request queue.
  - As soon as there are **no further pending requests in the current direction**, the head **reverses immediately** at the outermost request!
- **Advantage**: Eliminates wasteful head movement to empty boundaries.

---

#### 6. C-LOOK (Circular LOOK)
- **Policy**: A practical optimization of the C-SCAN algorithm.
  - The head moves in one direction servicing requests until it reaches the **highest pending request** in the queue.
  - Instead of proceeding to the end boundary ($\text{Max}-1$), the head immediately jumps directly back to the **lowest pending request** in the queue (without traveling to cylinder $0$).
  - No requests are serviced during the return trip.
- **Advantage**: Combines the uniform wait-time fairness of C-SCAN with the boundary-avoidance efficiency of LOOK. This is the algorithm of choice in modern operating systems.

!!! warning "⚠️ Common Pitfall: Boundary Movement in LOOK vs. SCAN"
    A frequent mistake in competitive examinations is treating LOOK as if it travels to the physical disk boundaries ($0$ or $\text{Max}-1$).
    
    - **SCAN**: The head ALWAYS moves until it reaches the physical boundary cylinder ($0$ or $\text{Max}-1$), even if no requests are pending at the boundary.
    - **LOOK**: The head reverses IMMEDIATELY after servicing the outermost pending request ($R_1$ or $R_m$). It NEVER visits the boundary cylinder unless a request explicitly lands on it!

---

### 5.2 Head Trajectory Comparative Visualization

```mermaid
flowchart TD
    direction TB
    subgraph SCAN_LOOK_Comparison["SCAN vs. LOOK Trajectory (Head at 53, Moving Up)"]
        direction TB
        S_START["Initial Head: 53 (Moving Up)"] --> S_UP["Service: 65, 67, 98, 122, 124, 183"]
        S_UP --> S_SCAN_EDGE["<b>SCAN:</b> Must touch physical boundary 199!"]
        S_SCAN_EDGE --> S_SCAN_REV["Reverse at 199 -> Service: 37, 14"]
        S_UP --> L_LOOK_EDGE["<b>LOOK:</b> Reverses immediately at request 183!"]
        L_LOOK_EDGE --> L_LOOK_REV["Reverse at 183 -> Service: 37, 14"]
    end
    subgraph CSCAN_CLOOK_Comparison["C-SCAN vs. C-LOOK Trajectory (Head at 53, Moving Up)"]
        direction TB
        C_START["Initial Head: 53 (Moving Up)"] --> C_UP["Service: 65, 67, 98, 122, 124, 183"]
        C_UP --> CS_EDGE["<b>C-SCAN:</b> Hits boundary 199 -> Jumps to boundary 0"]
        CS_EDGE --> CS_RESUME["From 0 -> Service: 14, 37"]
        C_UP --> CL_EDGE["<b>C-LOOK:</b> Stops at 183 -> Jumps to lowest request 14"]
        CL_EDGE --> CL_RESUME["From 14 -> Service: 37"]
    end
```

---

### 5.3 Comparative Algorithm Matrix

| Algorithm | Next Request Selection | Boundary Traversal ($0$ or $\text{Max}-1$) | Starvation Risk | Head Movement Efficiency | Variance of Response Time |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **FCFS** | Arrival order (FIFO) | ❌ No | **None (0%)** | Very Poor (Worst) | Low |
| **SSTF** | $\min \vert R_i - H \vert$ | ❌ No | **High (Severe)** | High | High (Unbounded) |
| **SCAN** | Sweeps bidirectionally | ✅ **Always** | None | Moderate / Good | Medium |
| **C-SCAN** | Sweeps unidirectionally | ✅ **Always (Both $0$ & $\text{Max}-1$)** | None | Moderate | **Lowest (Uniform)** |
| **LOOK** | Sweeps to outermost request | ❌ **Never** | None | **Very High** | Medium |
| **C-LOOK** | Sweeps to outermost request, jumps to lowest | ❌ **Never** | None | **Highest (Optimal)** | **Very Low** |

---

## 6. Mathematical Formulas for Head Movement & Pen-and-Paper Shortcuts

Calculating total head movement (total track traversals) under examination conditions can be tedious if calculated step-by-step. Applying mathematical shortcuts eliminates arithmetic errors.

Let the sorted pending request queue be:

$$ \{ R_1, R_2, R_3, \dots, R_m \} \quad \text{where} \quad R_1 < R_2 < \dots < R_m $$

Let the initial head position be $H$, and the disk cylinders be numbered $0$ to $\text{Max} - 1$.
Assume $R_k \le H \le R_{k+1}$ (the initial head position lies between requests $R_k$ and $R_{k+1}$).

---

### 6.1 Head Moving Towards Higher Cylinders ($H \to \text{Max}$)

#### 1. LOOK Formula (Moving Right)
The head moves right from $H$ to the maximum request $R_m$, then reverses and sweeps left down to the minimum request $R_1$:

$$ \text{Distance}_{\text{right}} = R_m - H $$

$$ \text{Distance}_{\text{left}} = R_m - R_1 $$

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{Total Seek}_{\text{LOOK}} = (R_m - H) + (R_m - R_1) = 2R_m - H - R_1} $$
</div>

---

#### 2. SCAN Formula (Moving Right)
The head moves right from $H$, touches the physical boundary $\text{Max} - 1$, then reverses and sweeps left down to $R_1$:

$$ \text{Distance}_{\text{right}} = (\text{Max} - 1) - H $$

$$ \text{Distance}_{\text{left}} = (\text{Max} - 1) - R_1 $$

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{Total Seek}_{\text{SCAN}} = [(\text{Max} - 1) - H] + [(\text{Max} - 1) - R_1] = 2(\text{Max} - 1) - H - R_1} $$
</div>

---

#### 3. C-LOOK Formula (Moving Right)
The head sweeps right from $H$ to $R_m$, jumps back to the smallest request $R_1$, and sweeps right up to $R_k$:
- **If the return jump is counted in seek distance**:

$$ \text{Phase 1 (Forward)} = R_m - H $$

$$ \text{Phase 2 (Return Jump)} = R_m - R_1 $$

$$ \text{Phase 3 (Final Forward)} = R_k - R_1 $$

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{Total Seek}_{\text{C-LOOK (With Return)}} = (R_m - H) + (R_m - R_1) + (R_k - R_1)} $$
</div>

- **If the return jump is excluded (free seek / non-servicing reset)**:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{Total Seek}_{\text{C-LOOK (Without Return)}} = (R_m - H) + (R_k - R_1)} $$
</div>

---

#### 4. C-SCAN Formula (Moving Right)
The head sweeps right from $H$ to the boundary $\text{Max} - 1$, jumps back to boundary $0$, and sweeps right up to $R_k$:
- **If the return jump is counted**:

$$ \text{Phase 1} = (\text{Max} - 1) - H $$

$$ \text{Phase 2 (Return Jump)} = (\text{Max} - 1) - 0 = \text{Max} - 1 $$

$$ \text{Phase 3} = R_k - 0 = R_k $$

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{Total Seek}_{\text{C-SCAN (With Return)}} = [(\text{Max} - 1) - H] + (\text{Max} - 1) + R_k = 2(\text{Max} - 1) - H + R_k} $$
</div>

- **If the return jump is excluded**:

<div style="overflow-x: auto; overflow-y: hidden;">
$$ \boxed{\text{Total Seek}_{\text{C-SCAN (Without Return)}} = [(\text{Max} - 1) - H] + R_k} $$
</div>

---

### 6.2 Head Moving Towards Lower Cylinders ($H \to 0$)

- **LOOK (Moving Left)**:

$$ \boxed{\text{Total Seek}_{\text{LOOK}} = (H - R_1) + (R_m - R_1) = H + R_m - 2R_1} $$

- **SCAN (Moving Left)**:

$$ \boxed{\text{Total Seek}_{\text{SCAN}} = (H - 0) + (R_m - 0) = H + R_m} $$

- **C-LOOK (Moving Left, with Return Jump)**:

$$ \boxed{\text{Total Seek}_{\text{C-LOOK}} = (H - R_1) + (R_m - R_1) + (R_m - R_{k+1})} $$

- **C-SCAN (Moving Left, with Return Jump)**:

$$ \boxed{\text{Total Seek}_{\text{C-SCAN}} = (H - 0) + (\text{Max} - 1) + [(\text{Max} - 1) - R_{k+1}]} $$

!!! tip "💡 Pro Tip: How GATE Frames C-SCAN Return Distance"
    Most standard GATE problems (e.g. GATE 2021, GATE 2024) **explicitly count the return jump** as part of total head movements because the physical actuator arm must mechanically travel across those cylinders.
    
    If a question states *"assume return movement does not incur seek overhead"* or asks *"total movement during read/write service"*, exclude the return jump. In numerical answer type (NAT) questions without clarification, state both conventions clearly or follow the standard convention of including the jump.

---

## 7. Step-by-Step Worked GATE PYQs

---

### PYQ 1: Comprehensive Six-Algorithm Disk Scheduling Comparison
*(Standard GATE Benchmark Archetype — Aligned with GATE 2021, 2023, 2025)*

**Problem Statement**:  
Consider a disk queue with requests for I/O to blocks on cylinders:

$$ \text{Queue} = [98, \; 183, \; 37, \; 122, \; 14, \; 124, \; 65, \; 67] $$

The disk head is currently at **cylinder 53** and is moving towards **larger cylinder numbers**. The disk has 200 cylinders numbered from **0 to 199**.

Calculate the total head movement (in cylinders) for:
1. First-Come, First-Served (FCFS)
2. Shortest Seek Time First (SSTF)
3. SCAN
4. LOOK
5. C-SCAN (including return jump)
6. C-LOOK (including return jump)

---

#### Solution & Step-by-Step Pen & Paper Traces

First, sort the request set for easy visualization:

$$ \text{Sorted Requests} = [14, \; 37, \; 65, \; 67, \; 98, \; 122, \; 124, \; 183] $$

The head is at $H = 53$, positioned between $37$ and $65$.

---

#### 1. First-Come, First-Served (FCFS)
Order of service: $53 \to 98 \to 183 \to 37 \to 122 \to 14 \to 124 \to 65 \to 67$.

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{ll}
\text{Step 1: } 53 \to 98 & \text{Movement: } |98 - 53| = 45 \\
\text{Step 2: } 98 \to 183 & \text{Movement: } |183 - 98| = 85 \\
\text{Step 3: } 183 \to 37 & \text{Movement: } |37 - 183| = 146 \\
\text{Step 4: } 37 \to 122 & \text{Movement: } |122 - 37| = 85 \\
\text{Step 5: } 122 \to 14 & \text{Movement: } |14 - 122| = 108 \\
\text{Step 6: } 14 \to 124 & \text{Movement: } |124 - 14| = 110 \\
\text{Step 7: } 124 \to 65 & \text{Movement: } |65 - 124| = 59 \\
\text{Step 8: } 65 \to 67 & \text{Movement: } |67 - 65| = 2
\end{array}
$$
</div>

$$ \text{Total FCFS Movement} = 45 + 85 + 146 + 85 + 108 + 110 + 59 + 2 = \mathbf{640 \text{ cylinders}} $$

---

#### 2. Shortest Seek Time First (SSTF)
Initial head at $53$. Pending requests: $\{14, 37, 65, 67, 98, 122, 124, 183\}$.

???+ example "Step-by-Step Pen & Paper Trace: SSTF Greedy Selection"
    At each step, calculate the absolute radial distance to all remaining candidates and pick the minimum:

    <div style="overflow-x: auto; overflow-y: hidden;">
    $$
    \begin{array}{ll}
    \text{Step 1: At } 53 & \text{Distances: } |65 - 53| = 12, \; |37 - 53| = 16 \implies \text{Next is } 65 \quad (\Delta = 12) \\
    \text{Step 2: At } 65 & \text{Distances: } |67 - 65| = 2, \; |37 - 65| = 28 \implies \text{Next is } 67 \quad (\Delta = 2) \\
    \text{Step 3: At } 67 & \text{Distances: } |37 - 67| = 30, \; |98 - 67| = 31 \implies \text{Next is } 37 \quad (\text{Crucial branch! } 30 < 31, \; \Delta = 30) \\
    \text{Step 4: At } 37 & \text{Distances: } |14 - 37| = 23, \; |98 - 37| = 61 \implies \text{Next is } 14 \quad (\Delta = 23) \\
    \text{Step 5: At } 14 & \text{Left partition exhausted; closest to right is } 98 \implies \text{Next is } 98 \quad (\Delta = |98 - 14| = 84) \\
    \text{Step 6: At } 98 & \text{Next closest is } 122 \implies \text{Next is } 122 \quad (\Delta = |122 - 98| = 24) \\
    \text{Step 7: At } 122 & \text{Next closest is } 124 \implies \text{Next is } 124 \quad (\Delta = |124 - 122| = 2) \\
    \text{Step 8: At } 124 & \text{Next closest is } 183 \implies \text{Next is } 183 \quad (\Delta = |183 - 124| = 59)
    \end{array}
    $$
    </div>

    Service order: $53 \to 65 \to 67 \to 37 \to 14 \to 98 \to 122 \to 124 \to 183$.

    $$ \text{Total SSTF Movement} = 12 + 2 + 30 + 23 + 84 + 24 + 2 + 59 = \mathbf{236 \text{ cylinders}} $$

---

#### 3. SCAN (Elevator)
Head moves towards larger cylinders: $53 \to 65 \to 67 \to 98 \to 122 \to 124 \to 183 \to \mathbf{199}$.  
Reverses at boundary $199$: $199 \to 37 \to 14$.

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{ll}
\text{Forward Sweep: } & 53 \to 199 \implies 199 - 53 = 146 \\
\text{Reverse Sweep: } & 199 \to 14 \implies 199 - 14 = 185
\end{array}
$$
</div>

$$ \text{Total SCAN Movement} = 146 + 185 = \mathbf{331 \text{ cylinders}} $$

*Shortcut Verification*:

$$ \text{Total} = 2(\text{Max} - 1) - H - R_1 = 2(199) - 53 - 14 = 398 - 67 = 331 \quad \checkmark $$

---

#### 4. LOOK
Head moves towards larger cylinders, stopping at the maximum request ($183$), then reverses down to $14$:
Order: $53 \to 65 \to 67 \to 98 \to 122 \to 124 \to 183 \to 37 \to 14$.

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{ll}
\text{Forward Sweep: } & 53 \to 183 \implies 183 - 53 = 130 \\
\text{Reverse Sweep: } & 183 \to 14 \implies 183 - 14 = 169
\end{array}
$$
</div>

$$ \text{Total LOOK Movement} = 130 + 169 = \mathbf{299 \text{ cylinders}} $$

*Shortcut Verification*:

$$ \text{Total} = 2R_m - H - R_1 = 2(183) - 53 - 14 = 366 - 67 = 299 \quad \checkmark $$

---

#### 5. C-SCAN
Head sweeps right to the boundary $199$, jumps to boundary $0$, then sweeps right up to $37$:
Order: $53 \to 65 \to 67 \to 98 \to 122 \to 124 \to 183 \to \mathbf{199} \implies \mathbf{0} \to 14 \to 37$.

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{ll}
\text{Forward Sweep to Boundary: } & 53 \to 199 \implies 199 - 53 = 146 \\
\text{Return Jump: } & 199 \to 0 \implies 199 - 0 = 199 \\
\text{Post-Jump Forward Sweep: } & 0 \to 37 \implies 37 - 0 = 37
\end{array}
$$
</div>

$$ \text{Total C-SCAN (With Return)} = 146 + 199 + 37 = \mathbf{382 \text{ cylinders}} $$

*(If return jump is excluded: $146 + 37 = 183\text{ cylinders}$).*

---

#### 6. C-LOOK
Head sweeps right to maximum request $183$, jumps back to minimum request $14$, then sweeps right up to $37$:
Order: $53 \to 65 \to 67 \to 98 \to 122 \to 124 \to 183 \implies 14 \to 37$.

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{ll}
\text{Forward Sweep: } & 53 \to 183 \implies 183 - 53 = 130 \\
\text{Return Jump: } & 183 \to 14 \implies 183 - 14 = 169 \\
\text{Post-Jump Forward Sweep: } & 14 \to 37 \implies 37 - 14 = 23
\end{array}
$$
</div>

$$ \text{Total C-LOOK (With Return)} = 130 + 169 + 23 = \mathbf{322 \text{ cylinders}} $$

*(If return jump is excluded: $130 + 23 = 153\text{ cylinders}$).*

---

### Summary of Results for PYQ 1

| Algorithm | Service Sequence | Total Movement (Cylinders) |
| :--- | :--- | :---: |
| **FCFS** | $53 \to 98 \to 183 \to 37 \to 122 \to 14 \to 124 \to 65 \to 67$ | **640** |
| **SSTF** | $53 \to 65 \to 67 \to 37 \to 14 \to 98 \to 122 \to 124 \to 183$ | **236** |
| **SCAN** | $53 \to \dots \to 183 \to \mathbf{199} \to 37 \to 14$ | **331** |
| **LOOK** | $53 \to \dots \to 183 \to 37 \to 14$ | **299** |
| **C-SCAN** | $53 \to \dots \to 183 \to \mathbf{199} \to \mathbf{0} \to 14 \to 37$ | **382** (or 183) |
| **C-LOOK** | $53 \to \dots \to 183 \to 14 \to 37$ | **322** (or 153) |

---

### PYQ 2: Hard Disk Capacity & Physical Address Bit Allocation
*(GATE CS 2015 / GATE CS 2018 Archetype)*

**Problem Statement**:  
A hard disk pack has 8 double-sided platters. The disk is formatted with:
- 1024 tracks per surface
- 512 sectors per track
- 512 bytes per sector

1. What is the total formatted capacity of the hard disk drive?
2. What is the capacity of a single cylinder?
3. If the disk is addressed at the byte level, how many bits are required for the physical address, and what is the exact bit allocation for Cylinder, Surface, Sector, and Byte Offset?

---

#### Solution & Derivation

**1. Total Formatted Capacity**:
- Number of platters $P = 8$.
- Double-sided platters $\implies N_{\text{surfaces}} = 8 \times 2 = 16 = 2^4$.
- Tracks per surface $T = 1024 = 2^{10}$.
- Sectors per track $S = 512 = 2^9$.
- Bytes per sector $B = 512 = 2^9\text{ bytes}$.

$$ \text{Capacity}_{\text{total}} = N_{\text{surfaces}} \times T \times S \times B $$

$$ \text{Capacity}_{\text{total}} = 2^4 \times 2^{10} \times 2^9 \times 2^9 = 2^{32} \text{ bytes} $$

$$ \boxed{\text{Capacity}_{\text{total}} = 4{,}294{,}967{,}296 \text{ bytes} = 4 \text{ GiB} = 4096 \text{ MiB}} $$

---

**2. Cylinder Capacity**:
A cylinder consists of all tracks across the 16 surfaces at a fixed radius:

$$ \text{Capacity}_{\text{cylinder}} = N_{\text{surfaces}} \times S \times B $$

$$ \text{Capacity}_{\text{cylinder}} = 2^4 \times 2^9 \times 2^9 = 2^{22} \text{ bytes} = \mathbf{4 \text{ MiB}} $$

---

**3. Physical Address Bit Allocation**:
Since total capacity is $2^{32}\text{ bytes}$, a physical byte address requires **32 bits**:

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{|c|c|c|c|}
\hline
\text{Field} & \text{Formula} & \text{Calculation} & \text{Allocated Bits} \\
\hline
\text{Cylinder Index} & \log_2(T) & \log_2(1024) & 10 \text{ bits} \\
\text{Surface / Head Index} & \log_2(N_{\text{surfaces}}) & \log_2(16) & 4 \text{ bits} \\
\text{Sector Index} & \log_2(S) & \log_2(512) & 9 \text{ bits} \\
\text{Byte Offset} & \log_2(B) & \log_2(512) & 9 \text{ bits} \\
\hline
\textbf{Total} & & 10 + 4 + 9 + 9 & \mathbf{32 \text{ bits}} \\
\hline
\end{array}
$$
</div>

---

### PYQ 3: Data Transfer Rate & Sequential vs. Random Access Latency
*(GATE CS 2013 / GATE CS 2019 Archetype)*

**Problem Statement**:  
A magnetic hard disk has the following specifications:
- Rotational speed: $7200\text{ RPM}$
- Sectors per track: $200$
- Bytes per sector: $512\text{ bytes}$
- Average seek time: $7.5\text{ ms}$
- Controller overhead: Negligible ($0\text{ ms}$)

Calculate:
1. The average rotational latency in milliseconds.
2. The sustained data transfer rate of the disk in MB/s (where $1\text{ MB} = 10^6\text{ bytes}$).
3. The time taken to read a $100\text{ KB}$ file ($100 \times 1024\text{ bytes} \approx 200\text{ sectors}$) stored **contiguously on a single track**.
4. The time taken to read the same $100\text{ KB}$ file if its 200 sectors are **scattered randomly across different cylinders**.

---

#### Solution & Derivation

**1. Average Rotational Latency**:

$$ T_{\text{rev}} = \frac{60}{7200} \text{ seconds} = \frac{1}{120} \text{ s} = \frac{1000}{120} \text{ ms} \approx 8.333 \text{ ms} $$

$$ \boxed{T_{\text{rot, avg}} = \frac{T_{\text{rev}}}{2} = \frac{8.333}{2} \approx \mathbf{4.167 \text{ ms}}} $$

---

**2. Sustained Data Transfer Rate**:
In one full revolution ($T_{\text{rev}} = \frac{1}{120}\text{ s}$), one entire track ($200 \times 512\text{ bytes} = 102{,}400\text{ bytes}$) is read:

$$ R_{\text{transfer}} = \frac{102{,}400 \text{ bytes}}{1/120 \text{ s}} = 102{,}400 \times 120 = 12{,}288{,}000 \text{ bytes/s} $$

$$ \boxed{R_{\text{transfer}} = \mathbf{12.288 \text{ MB/s}}} $$

---

**3. Sequential Read Time (200 Contiguous Sectors)**:
Because $200\text{ sectors}$ constitutes an entire track, reading the file requires:
- 1 seek to the track: $T_{\text{seek}} = 7.5\text{ ms}$
- 1 rotational latency: $T_{\text{rot, avg}} = 4.167\text{ ms}$
- 1 full revolution to transfer the entire track: $T_{\text{transfer}} = T_{\text{rev}} = 8.333\text{ ms}$

$$ T_{\text{sequential}} = 7.5 + 4.167 + 8.333 = \mathbf{20.0 \text{ ms}} $$

---

**4. Random Read Time (200 Scattered Sectors)**:
For each of the 200 sectors, an independent seek, rotational latency, and single-sector transfer are required:
- Time to transfer one sector:

$$ T_{\text{sector}} = \frac{T_{\text{rev}}}{200} = \frac{8.333 \text{ ms}}{200} = 0.04167 \text{ ms} $$

- Time to access one scattered sector:

$$ T_1 = T_{\text{seek}} + T_{\text{rot, avg}} + T_{\text{sector}} = 7.5 + 4.167 + 0.04167 = 11.70867 \text{ ms} $$

- Time to access all 200 scattered sectors:

$$ T_{\text{random}} = 200 \times 11.70867 \text{ ms} = 2341.73 \text{ ms} \approx \mathbf{2.34 \text{ seconds}} $$

$$ \frac{T_{\text{random}}}{T_{\text{sequential}}} = \frac{2341.73}{20.0} \approx \mathbf{117 \times \text{ slower!}} $$

---

### PYQ 4: Sector Interleaving & Rotational Latency Penalty
*(GATE CS 2006 / Gateopedia Classic Archetype)*

**Problem Statement**:  
A hard disk rotates at $3600\text{ RPM}$ and has $32\text{ sectors}$ per track. The disk read head is positioned over Sector $0$. 
The CPU requires $1.2\text{ ms}$ of processing time after reading each sector to empty the controller buffer before it can issue a command to read the next logical sector.

1. If the disk has a **1:1 interleaving factor** (sectors numbered contiguously $0, 1, 2, \dots, 31$), how many total revolutions and how much total time is required to read the entire track of 32 sectors?
2. What is the optimal interleaving factor that allows the entire track to be read with minimum rotational delay, and what is the resulting total time?

---

#### Solution & Derivation

**1. Time Per Sector**:

$$ T_{\text{rev}} = \frac{60}{3600} \text{ s} = \frac{1}{60} \text{ s} = \frac{1000}{60} \text{ ms} = 16.667 \text{ ms} $$

$$ T_{\text{sector}} = \frac{T_{\text{rev}}}{32} = \frac{16.667 \text{ ms}}{32} = 0.5208 \text{ ms} $$

**Under 1:1 Interleaving**:
- The head reads Sector $0$ ($0.5208\text{ ms}$).
- The CPU processes Sector $0$ for $1.2\text{ ms}$.
- Total elapsed time since Sector $0$ started passing: $0.5208 + 1.2 = 1.7208\text{ ms}$.
- How many physical sectors have rotated past the head in $1.7208\text{ ms}$?

$$ \frac{1.7208 \text{ ms}}{0.5208 \text{ ms/sector}} = 3.304 \text{ sectors} $$

- By the time the CPU is ready to read logical Sector $1$, physical sectors $0, 1, 2$, and $3$ have already rotated past the head!
- The head is currently over physical Sector $4$. To read logical Sector $1$, it must wait for the disk to complete the remainder of the revolution!
- Thus, **reading each subsequent logical sector requires 1 full revolution**.
- Total revolutions for 32 sectors $= \mathbf{32 \text{ revolutions}}$.

$$ \text{Total Time} = 32 \times T_{\text{rev}} = 32 \times 16.667 \text{ ms} \approx \mathbf{533.34 \text{ ms}} $$

---

**2. Optimal Interleaving Factor**:
- To read the next logical sector without missing it, the physical distance between logical Sector $k$ and logical Sector $k+1$ must allow at least $1.2\text{ ms}$ of CPU processing time:

$$ N_{\text{gap\_sectors}} \times T_{\text{sector}} \ge t_{\text{proc}} $$

$$ N_{\text{gap\_sectors}} \times 0.5208 \text{ ms} \ge 1.2 \text{ ms} \implies N_{\text{gap\_sectors}} \ge \frac{1.2}{0.5208} = 2.304 $$

- We need at least $\lceil 2.304 \rceil = 3$ sector intervals between consecutive logical sectors.
- Therefore, consecutive logical sectors should be placed every $3^{\text{rd}}$ or $4^{\text{th}}$ physical slot (**1:3 or 1:4 interleaving**).
- With an optimal interleaving factor of **1:4**, the track can be completely read in just **4 revolutions**:

$$ \text{Total Time}_{\text{optimal}} = 4 \times 16.667 \text{ ms} \approx \mathbf{66.67 \text{ ms}} $$

$$ \text{Speedup} = \frac{533.34 \text{ ms}}{66.67 \text{ ms}} = \mathbf{8.0 \times \text{ faster!}} $$

---

## 8. Solid-State Drives (SSD) vs. Hard Disk Drives (HDD)

Modern computing systems increasingly replace mechanical HDDs with **Solid-State Drives (SSDs)** built from non-volatile NAND flash memory. Understanding their structural differences is crucial for modern computer systems architecture:

```mermaid
flowchart TD
    direction TB
    subgraph HDD_Model["Magnetic Hard Disk Drive (HDD)"]
        direction TB
        H1["Physical moving parts: Spindle & Actuator"]
        H2["Access latency dominated by Seek & Rotational Latency (~5 - 10 ms)"]
        H3["Random access is 50x - 100x slower than sequential access"]
        H4["Requires Disk Scheduling (SSTF, LOOK, C-LOOK) to order requests"]
    end
    subgraph SSD_Model["Solid-State Drive (SSD)"]
        direction TB
        S1["Pure semiconductor: NAND Flash Memory Cells"]
        S2["Zero moving parts: Uniform electronic access time (~10 - 100 microseconds)"]
        S3["Random access is almost as fast as sequential access"]
        S4["Disk Scheduling is obsolete; uses NVMe multi-queue & Wear Leveling"]
    end
```

### 8.1 Key Architectural Comparisons

| Characteristic | Magnetic Hard Disk Drive (HDD) | Solid-State Drive (SSD) |
| :--- | :--- | :--- |
| **Physical Mechanism** | Electromechanical rotating platters & magnetic heads | Semiconductor NAND flash memory floating-gate / 3D charge-trap cells |
| **Random Access Latency** | $5\text{--}10\text{ ms}$ (Mechanical seek + rotation) | $10\text{--}100\ \mu\text{s}$ (Electronic wordline assertion) |
| **Throughput** | $\approx 100\text{--}250\text{ MB/s}$ | $\approx 3500\text{--}7500\text{ MB/s}$ (PCIe Gen 4/5 NVMe) |
| **IOPS (I/O Operations / Sec)**| $\approx 100\text{--}200\text{ IOPS}$ | $\approx 500{,}000\text{--}1{,}000{,}000\text{ IOPS}$ |
| **Erase Granularity** | Overwrite in place directly on track sector | Cannot overwrite in place; must erase an entire **Flash Block** ($\approx 2\text{--}8\text{ MB}$) before programming a **Flash Page** ($\approx 4\text{--}16\text{ KB}$) |
| **Disk Scheduling Need** | **Mandatory** (SSTF, LOOK, C-LOOK to reduce seek overhead) | **Unnecessary / Harmful** (Simple FIFO or Noop / MQ-Deadline scheduler; scheduling adds CPU overhead without mechanical benefits) |
| **Failure Modes** | Mechanical wear, motor failure, head crashes | Finite P/E (Program/Erase) cycle endurance, managed by **Wear Leveling** algorithms |

---

## 9. Comprehensive Formula Cheat-Sheet for GATE

<div style="overflow-x: auto; overflow-y: hidden;">
$$
\begin{array}{|l|l|}
\hline
\textbf{Metric} & \textbf{Formula} \\
\hline
\text{Total Formatted Capacity} & N_{\text{surfaces}} \times T_{\text{tracks/surface}} \times S_{\text{sectors/track}} \times B_{\text{bytes/sector}} \\
\hline
\text{Cylinder Capacity} & N_{\text{surfaces}} \times S_{\text{sectors/track}} \times B_{\text{bytes/sector}} \\
\hline
\text{Total Cylinders} & N_{\text{cylinders}} = N_{\text{tracks/surface}} \\
\hline
\text{Full Revolution Time} & T_{\text{rev}} = \frac{60}{N} \text{ seconds} = \frac{60{,}000}{N} \text{ ms} \quad (N = \text{RPM}) \\
\hline
\text{Average Rotational Latency} & T_{\text{rot, avg}} = \frac{T_{\text{rev}}}{2} = \frac{30{,}000}{N} \text{ ms} \\
\hline
\text{Data Transfer Rate} & R_{\text{transfer}} = (S \times B) \times \left(\frac{N}{60}\right) \text{ bytes/second} \\
\hline
\text{Transfer Time for } k \text{ sectors} & T_{\text{transfer}} = \frac{k}{S} \times T_{\text{rev}} = \frac{k \times B}{R_{\text{transfer}}} \\
\hline
\text{Total Access Time} & T_{\text{access}} = T_{\text{seek}} + T_{\text{rot}} + T_{\text{transfer}} + T_{\text{controller}} \\
\hline
\text{LOOK Seek Distance (Moving Right)} & \text{Total Seek} = 2R_{\max} - H - R_{\min} \\
\hline
\text{SCAN Seek Distance (Moving Right)} & \text{Total Seek} = 2(\text{Max} - 1) - H - R_{\min} \\
\hline
\text{C-LOOK Seek Distance (With Jump)} & \text{Total Seek} = (R_{\max} - H) + (R_{\max} - R_{\min}) + (R_{\text{prev}} - R_{\min}) \\
\hline
\text{C-SCAN Seek Distance (With Jump)} & \text{Total Seek} = 2(\text{Max} - 1) - H + R_{\text{prev}} \\
\hline
\end{array}
$$
</div>
