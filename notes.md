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








