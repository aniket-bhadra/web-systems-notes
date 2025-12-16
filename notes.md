# Why HTTP Is Insecure and How HTTPS Fixes It

## 1. HTTP: Plain Text Communication

In **HTTP**, the client sends data to the server in **plain text**.

- No encryption  
- No encoding  
- Raw readable data  

If an attacker sits between the client and server (Man-in-the-Middle), they can:

- Read all data  
- Modify requests and responses  

**Result:** HTTP is fundamentally insecure.

---

## 2. Why Encryption Is Needed

To secure communication, we must **encrypt data** so that even if it is intercepted, it cannot be read or altered.

---

## 3. Why Symmetric Encryption Alone Is Not Enough

**Symmetric encryption** uses the **same key** for encryption and decryption.

Problem:

- Client must send the symmetric key to the server
- If the key is sent as-is, an attacker can steal it
- Once the key is stolen, all data can be decrypted

**Conclusion:** Symmetric encryption alone does not solve the problem.

---

## 4. Asymmetric Encryption to the Rescue

**Asymmetric encryption** uses two keys:

- **Public key** → encrypts  
- **Private key** → decrypts  

Flow:

1. Server generates a public–private key pair  
2. Server sends **only its public key** to the client  
3. Client generates a **symmetric key**  
4. Client encrypts the symmetric key using the server’s public key  
5. Server decrypts it using its private key  

Now:

- Only the server can decrypt the symmetric key
- Attacker cannot decrypt even if they intercept it

Both client and server now safely share the same symmetric key.

---

## 5. Fast Secure Communication

After key exchange:

- Client encrypts all data using the symmetric key  
- Server decrypts using the same symmetric key  

**Reason:** Symmetric encryption is fast and efficient for large data.

---

## 6. The Major Hole: Man-in-the-Middle Attack

Problem:

- Attacker intercepts server’s public key
- Replaces it with attacker’s own public key

Attack flow:

1. Client encrypts symmetric key using attacker’s public key  
2. Attacker decrypts it using attacker’s private key  
3. Attacker reads/modifies data  
4. Attacker re-encrypts data using server’s real public key  
5. Server receives data without knowing it was intercepted  

**This is the classic Man-in-the-Middle (MITM) attack.**

---

## 7. The Fix: SSL/TLS Certificates

To prevent fake public keys, we use **SSL certificates**.

### What the Server Does

1. Server goes to a trusted **Certificate Authority (CA)** (e.g., Let’s Encrypt)
2. Sends its public key and domain name
3. CA issues a **signed certificate**

The certificate contains:

- Server’s public key  
- Server’s domain name  
- CA’s digital signature (hash signed with CA’s private key)

---

## 8. How the Client Verifies the Server

When a client connects, the server sends:

- Its public key  
- Its SSL certificate  

Client verification:

1. Client checks the certificate issuer  
2. Client already has the CA’s public key installed (OS/browser)  
3. Client verifies the certificate signature using CA’s public key  

Results:

- **Valid signature** → public key is genuine  
- **Invalid signature** → connection is immediately dropped  

---

## 9. Complete Secure Flow (Short Version)

1. Server sends **certificate + public key**  
2. Client verifies certificate using **CA public key**  
3. If valid, client encrypts a **new symmetric key** using server’s public key  
4. Server decrypts symmetric key using private key  
5. Both share the same symmetric key  
6. All communication is encrypted using the symmetric key  

---

## 10. Final Result

- Identity of the server is verified  
- Symmetric key is exchanged securely  
- Data is encrypted, fast, and tamper-proof  

**This is how HTTPS provides secure communication.**

# WebAssembly (Wasm) – Why It Exists and How It Is Used

## 1. JavaScript Performance Reality

JavaScript is excellent for:
- UI rendering
- Buttons, events, user interactions
- DOM manipulation
- Browser APIs

However, JavaScript is **not efficient for heavy CPU-bound work**, such as:
- Pixel-by-pixel image processing
- Video/audio processing
- Complex mathematical computations
- Large data transformations

---

## 2. Why Other Languages Are Faster

Languages like **C, C++, Rust, and Go** are faster for CPU-intensive tasks because they:
- Are low-level compiled languages
- Provide direct memory control
- Have predictable performance
- Are widely used for high-performance system-level work
- Have large ecosystems of optimized libraries

---

## 3. The Core Problem

Browsers **cannot run C, C++, Rust, or Go directly**.

So:
- We cannot ship native binaries to browsers
- We cannot replace JavaScript in the browser

---

## 4. The Solution: WebAssembly

Instead of rewriting everything in JavaScript:

- Write **CPU-heavy logic** in C / C++ / Rust / Go
- **Compile (not transpile)** that code into **WebAssembly (.wasm)**
- Run that WebAssembly inside the browser

---

## 5. What WebAssembly Is

**WebAssembly (Wasm)** is:
- A low-level, binary instruction format
- Designed to run **fast and safely** inside browsers
- Executed by the browser’s WebAssembly runtime
- Sandboxed and secure

Important limitations:
- No direct access to the DOM
- No direct access to browser APIs
- No direct access to OS, filesystem, or network

---

## 6. JavaScript + WebAssembly Interaction

JavaScript acts as the **controller**:

1. JavaScript loads the `.wasm` file
2. JavaScript calls WebAssembly functions
3. JavaScript passes data to WebAssembly
4. WebAssembly performs fast computation
5. WebAssembly returns results
6. JavaScript updates the UI

The browser:
- Runs JavaScript in the JavaScript engine
- Runs WebAssembly in the WebAssembly runtime
- Already knows how to execute `.wasm` files

---

## 7. Real Example: Photo Editor 

### What JavaScript Handles
- UI rendering
- Buttons and menus
- Zoom, drag, resize interactions
- Event handling

### The Performance Problem
Operations like:
- Blur
- Rotate
- Resize
- Apply filters  

require:
- Pixel-by-pixel computation
- Heavy math
- Large memory operations  

JavaScript can do this, but **slowly**.

---

## 8. Using WebAssembly for Heavy Work

Solution:

1. Write image-processing logic in **C / C++ / Rust**
2. Compile it to **WebAssembly**
3. Attach the `.wasm` file to the web app
4. Load it explicitly using JavaScript
5. Pass image data from JavaScript to WebAssembly
6. Perform computation inside WebAssembly
7. Return processed data to JavaScript
8. Update the image on the page using JavaScript

---

## 9. Execution Model Inside the Browser

The entire codebase is shipped to the browser:

- JavaScript → executed by the JS engine
- WebAssembly → executed by the Wasm runtime

Both run **side by side**, not replacing each other.

---

## 10. Browser Sandbox Model

### What Is the Browser Sandbox?

A **sandbox** is a secure, isolated runtime environment controlled by the browser.

- JavaScript runs inside the sandbox
- WebAssembly also runs inside the sandbox

### Security Rules

JavaScript:
- No direct OS access
- No direct filesystem access
- No direct network access
- Uses only browser-provided APIs

WebAssembly:
- Even more restricted than JavaScript
- No DOM access
- No browser API access
- Can interact with the browser **only through JavaScript**

---

## 11. Sandbox Isolation

- Browsers use **multiple sandboxes**
- Isolation is done per:
  - Tab
  - Site
  - Process




Inside each sandbox:
- Separate execution contexts for JavaScript
- Separate execution contexts for WebAssembly

---

## 12. Final Summary

- JavaScript remains the core language of the web
- WebAssembly does **not**

# Program, Process, Threads, and CPU Execution

## Program, Process, and Memory

- Code stored on disk is a **program**.
- When the user double-clicks the program, the OS loads and maps that code into RAM and allocates memory regions for it. That running instance is called a **process**.
- The OS allocates and maps four main types of memory into a process’s virtual address space:
  - **Code segment** (instructions, read-only)
  - **Global / static data**
  - **Heap**
  - **Stacks**

### Threads and Memory Sharing

If a process has multiple threads:
- Code segment, global/static data, and heap are **shared** across all threads
- Each thread gets its **own stack**
- Each thread also has its **own execution state**

The same program file can create multiple processes, and each process has:
- Its own independent memory
- Its own execution state

**Execution state** = the exact point and condition where a thread was running, so the CPU knows which instruction to run next and with what data.

---

## Threads and Instruction Execution

- Once the process is running, instructions from the code segment are fetched from memory and executed by the CPU.
- The logical execution context that determines which sequence of instructions is executed next is called a **thread**.
- A thread is **not a physical component**; it is a logical execution context created and managed by the OS.
- A thread does **not move data**. It only stores execution context:
  - Instruction pointer (program counter)
  - Saved register state
  - Stack state

This context tells the CPU which instruction to execute next.

### Data Flow vs Thread Role

- Data flows through hardware:
  - RAM → CPU caches (L3 → L2 → L1) → registers
- Threads only define **which instruction will be executed next** by the CPU core.

---

## Single-threaded vs Multi-threaded Processes

### Single-threaded Application
- The process has one execution path
- All instructions flow through that single thread
- If the thread blocks (I/O, sleep, wait), the entire application stalls

### Multi-threaded Application
- The process has multiple execution paths (threads)
- All threads share the same code segment and heap
- Each thread has its own stack and execution state
- If one thread blocks, the process can continue via other threads

Important clarifications:
- Instructions are **not divided** between threads
- Each thread can execute **any instruction** from the same code segment
- A process has one code base, and all threads read from that same code segment

Each thread has:
- **1 program counter**
- **1 stack** (allocated within the process’s address space by the OS)
- **1 register set**

Each thread independently chooses its next instruction using its own program counter.

---

## OS Threads, Hardware Threads, and the CPU

- Each instruction is fetched and executed according to an **OS thread’s** program counter.
- An **OS thread** is mapped to a **CPU hardware thread**.
- A hardware thread is also a **logical execution path**, not a physical component.
- Through the hardware thread, the instruction stream enters a **physical CPU core** for execution.

### CPU Core and Hardware Threads

- A CPU core owns one or more hardware threads.
- Each hardware thread has its own architectural state:
  - Program counter
  - Registers
- This allows the core to accept and interleave instruction streams from different OS threads.
- A core can expose one or more hardware threads; the number depends on CPU design.

---

## How Instructions Actually Run on a Core

- An entire thread does **not** enter the CPU core.
- Instead:
  - Instructions from that thread are streamed into the core in order
  - The CPU executes them one by one
- Internally, the CPU may pipeline, reorder, or overlap instructions for performance.

Architecturally:
- One CPU core can handle one instruction stream from one OS-level thread at a time
- With **Hyper-Threading / SMT**, a core exposes multiple hardware threads and interleaves instruction streams from multiple OS threads

Execution pattern:
- Execute a few instructions from OS Thread A
- Then a few from OS Thread B
- Then switch back to OS Thread A  
All within a very small time window, using the same execution units.

This interleaving **appears parallel**, even though execution units are shared.

---

## Scheduling and Parallelism

- The OS can schedule multiple threads on the same core
- They are **not truly parallel** like threads running on separate cores
- **True parallel execution** happens only when threads run on different physical cores

---

## What a Thread Does *Not* Contain

- A thread does **not** carry or hold data
- A thread does **not** store program instructions
- “Thread runs instructions” means:
  - The CPU executes the thread’s instructions
  - Those instructions cause the CPU to fetch data from RAM

Thread = **which instructions are running**, not where data lives.

Data flows from:
- RAM → L3 → L2 → L1 → registers

---

## OS Thread Execution State (Precise Meaning)

An OS thread stores **execution state**, which includes:
- Instruction pointer (program counter)
- Register state (saved snapshot of CPU registers)
- Stack state

It does **not** store program data or program instructions.

Technically:
- RAM stores the bits representing the saved CPU register snapshot
- The OS labels those bits as belonging to a specific OS thread

---

## Context Switching

- When the OS scheduler assigns an OS thread to a CPU core:
  - The OS loads the thread’s saved execution state from memory into CPU registers
  - The CPU resumes execution from that exact point

This execution state tells the CPU **where to continue execution**.

---

## CPU Hardware Threads (SMT)

- A CPU hardware thread is a logical execution slot inside a CPU core.
- It allows a single core to run multiple OS threads simultaneously by:
  - Sharing the core’s execution resources
- Hardware threads enable parallel instruction streams **within one core**.

Parallel execution on one core (via hardware threads):
- Works for OS threads from the **same process** or **different processes**
- Is limited by shared execution resources

# File I/O, Page Cache, mmap(), and Data Flow (Node.js + OS + CPU)

## read() vs mmap(): Who Decides Copy vs Map

Once data is in the **page cache**, the OS does not choose between copy or map.  
The **application explicitly decides**:

- `read()` → OS **copies** data from page cache to user space
- `mmap()` → OS **maps** page cache pages into the process address space

In Node.js:
- Almost all file reads (`fs.readFile`, `fs.read`, streams) use **copy-based syscalls** (`read()`).

---

## Step 1: Normal File Read (read)

1. File exists on disk.
2. App requests file data.
3. OS:
   - Reads file from disk → RAM **page cache**
   - Copies data from page cache → app’s user-space memory
4. App reads data from its own allocated memory.

This is `read()`.

---

## Step 2: What mmap() Asks For

App tells OS:
> “Do not copy the file. Just give me a memory address that represents the file.”

OS accepts.

---

## Step 3: What the OS Actually Does (mmap)

- No data is copied.
- File may not be read from disk yet.
- OS only:
  - Reserves a virtual address range for the process
  - Creates a mapping rule:
    - “These virtual addresses map to this file”

At this point:
- File may still be on disk
- RAM may be empty
- Only a mapping **promise** exists

---

## Step 4: App Touches the Mapped Memory

- App reads from the mapped address.
- CPU checks RAM → data not present.
- CPU raises a **page fault** to the OS.

---

## Step 5: OS Handles the Page Fault

OS:
- Reads required file data from disk
- Loads it into RAM **page cache**
- Maps that page cache page to the process’s virtual address

---

## Step 6: App Continues

- CPU retries the instruction.
- Data is now in RAM.
- App reads the value.
- App is unaware this happened.

---

## Step 7: Subsequent Access

- No disk access
- No copying
- Direct access via RAM page cache

---

## One-Sentence Rule

- `read()` → copies file data into the app’s memory  
- `mmap()` → gives the app a memory address that directly maps to file data in the page cache

---

## CPU Needs the Data

The CPU cannot operate directly on RAM.  
It can only operate on data inside **CPU registers**.

### What Actually Happens

- File data is already in RAM (app-allocated memory).
- OS scheduler assigns an OS thread to a CPU core.
- CPU executes that thread’s instructions.
- When data is needed, hardware automatically:
  - Pulls data from RAM
  - Moves it through caches: **L3 → L2 → L1**
  - Places it into **CPU registers**
- CPU executes instructions using registers.

This flow is fully **hardware-managed**.

---

## Node.js Example: Read, Modify, Append

### Reading the File

```js
fs.readFile("notes.txt")
````

OS:

* Disk → page cache
* Page cache → Node.js memory

File content in memory:

```
Hello World
```

---

### Modifying the File in Node.js

```js
fs.appendFile("notes.txt", "\nedited by nodejs")
```

Hardware-level flow:

* OS thread scheduled on CPU core
* CPU loads bytes from Node.js memory into registers
* CPU creates new bytes:

```
Hello World
edited by nodejs
```

Important:

* CPU works **only in registers**
* Hardware automatically writes results back:

  * Registers → L1 → L2 → L3 → RAM

Node.js and the OS do not manually manage caches.

---

## Writing Back to Disk

* OS copies updated data:

  * Node.js memory → page cache
* OS schedules disk write
* Disk file becomes:

```
Hello World
edited by nodejs
```

---

## Important Truths

* Node.js never modifies disk files directly
* CPU never modifies RAM directly
* All modification happens in CPU registers
* Disk changes only occur when OS writes page cache to disk

---

## Sending an HTTP Response Instead of Writing to Disk

Scenario:

* File read and modified in Node.js memory
* We want to send it to an HTTP client
* We do **not** want to write to disk

Up to this point, everything is identical:

* Disk → page cache → Node.js memory
* CPU modifies data only in registers
* Hardware writes updated data back to RAM

---

## What Changes (Key Part)

Instead of `fs.writeFile()`:

```js
res.end(updatedData)
```

---

## HTTP Response Flow

### Step 1: CPU Builds the Response

* CPU reads updated data from Node.js memory
* CPU builds HTTP headers
* CPU combines headers + body
* All formatting happens in registers

---

### Step 2: Copy to Kernel Network Buffer

* CPU copies response bytes:

  * Node.js memory → kernel network buffer
* This copy is required in normal Node.js networking

---

### Step 3: NIC Sends Data (DMA)

* OS gives NIC the buffer address
* NIC uses **DMA** to read data directly from RAM
* Data is sent to the client
* CPU does not copy bytes during transmission

---

## What Does NOT Happen

* ❌ No disk write
* ❌ Page cache not flushed
* ❌ File on disk unchanged

The updated data exists only in RAM.

---

## Final Mental Model

```
Disk
 → Page Cache
 → Node.js Memory
 → CPU Registers (modify)
 → Node.js Memory (updated)
 → Kernel Network Buffer
 → NIC (DMA)
 → HTTP Client
```

---

## One-Line Clarity Statement

When Node.js updates file data and sends it as an HTTP response, the data flows
**RAM → CPU → RAM → NIC → client**, and never goes back to disk.

---

## writeFile vs res.send: The Real Meaning

```js
updateData = read from disk + "edited by nodejs"
```

* Data processing starts **when data is edited in memory**
* `writeFile()` and `res.send()` only decide **where the already-modified data goes**

### For `writeFile`

* Node.js memory → page cache → disk

### For HTTP response

* Node.js memory → kernel network buffer → NIC → client

Even this:

```js
fs.writeFile("notes.txt", "\nedited by nodejs")
```

Still means:

* Data is created and processed in memory first
* The call only chooses the destination






