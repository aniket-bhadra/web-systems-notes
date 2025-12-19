# Notes

## Table of Contents

- [Why HTTP Is Insecure and How HTTPS Fixes It](#why-http-is-insecure-and-how-https-fixes-it)
  - [1. HTTP: Plain Text Communication](#1-http-plain-text-communication)
  - [2. Why Encryption Is Needed](#2-why-encryption-is-needed)
  - [3. Why Symmetric Encryption Alone Is Not Enough](#3-why-symmetric-encryption-alone-is-not-enough)
  - [4. Asymmetric Encryption to the Rescue](#4-asymmetric-encryption-to-the-rescue)
  - [5. Fast Secure Communication](#5-fast-secure-communication)
  - [6. The Major Hole: Man-in-the-Middle Attack](#6-the-major-hole-man-in-the-middle-attack)
  - [7. The Fix: SSL/TLS Certificates](#7-the-fix-ssltls-certificates)
  - [8. How the Client Verifies the Server](#8-how-the-client-verifies-the-server)
  - [9. Complete Secure Flow (Short Version)](#9-complete-secure-flow-short-version)
  - [10. Final Result](#10-final-result)
  - [11. Modern TLS Note: Forward Secrecy](#11-modern-tls-note-forward-secrecy)
- [WebAssembly (Wasm): Why It Exists and How It Is Used](#webassembly-wasm-why-it-exists-and-how-it-is-used)
  - [1. JavaScript Performance Reality](#1-javascript-performance-reality)
  - [2. Why Other Languages Are Faster](#2-why-other-languages-are-faster)
  - [3. The Core Problem](#3-the-core-problem)
  - [4. The Solution: WebAssembly](#4-the-solution-webassembly)
  - [5. What WebAssembly Is](#5-what-webassembly-is)
  - [6. JavaScript and WebAssembly Interaction](#6-javascript-and-webassembly-interaction)
  - [7. Real Example: Photo Editor](#7-real-example-photo-editor)
  - [8. Using WebAssembly for Heavy Work](#8-using-webassembly-for-heavy-work)
  - [9. Execution Model Inside the Browser](#9-execution-model-inside-the-browser)
  - [10. Browser Sandbox Model](#10-browser-sandbox-model)
  - [11. Sandbox Isolation](#11-sandbox-isolation)
  - [12. Final Summary](#12-final-summary)
- [Program, Process, Threads, and CPU Execution](#program-process-threads-and-cpu-execution)
  - [Program, Process, and Memory](#program-process-and-memory)
  - [Threads and Memory Sharing](#threads-and-memory-sharing)
  - [Threads and Instruction Execution](#threads-and-instruction-execution)
  - [Single-Threaded vs Multi-Threaded Processes](#single-threaded-vs-multi-threaded-processes)
  - [OS Threads, Hardware Threads, and the CPU](#os-threads-hardware-threads-and-the-cpu)
  - [How Instructions Run on a Core](#how-instructions-run-on-a-core)
  - [Scheduling and Parallelism](#scheduling-and-parallelism)
  - [What a Thread Does Not Contain](#what-a-thread-does-not-contain)
  - [OS Thread Execution State](#os-thread-execution-state)
  - [Context Switching](#context-switching)
  - [CPU Hardware Threads (SMT)](#cpu-hardware-threads-smt)
- [File I/O, Page Cache, and mmap() in Node.js](#file-io-page-cache-and-mmap-in-nodejs)
  - [read() vs mmap(): Who Decides](#read-vs-mmap-who-decides)
  - [Normal File Read with read()](#normal-file-read-with-read)
  - [How mmap() Works](#how-mmap-works)
  - [How the CPU Gets the Data](#how-the-cpu-gets-the-data)
  - [Node.js Example: Read, Modify, Write](#nodejs-example-read-modify-write)
  - [Writing Back to Disk](#writing-back-to-disk)
  - [Sending an HTTP Response Instead of Writing to Disk](#sending-an-http-response-instead-of-writing-to-disk)
  - [Final Mental Model](#final-mental-model)
  - [Important Truths](#important-truths)
  - [writeFile vs res.end](#writefile-vs-resend)

---

# Why HTTP Is Insecure and How HTTPS Fixes It

## 1. HTTP: Plain Text Communication

In **HTTP**, the client and server exchange data in **plain text**.

- No encryption
- Raw, readable data

If an attacker sits between the client and server (Man-in-the-Middle), they can:

- Read all data
- Modify requests and responses

**Result:** HTTP is fundamentally insecure.

## 2. Why Encryption Is Needed

To secure communication, data must be **encrypted** so that even if it is intercepted, it cannot be read. It must also be protected against tampering, so that any modification is detected (TLS provides both).

## 3. Why Symmetric Encryption Alone Is Not Enough

**Symmetric encryption** uses the **same key** for encryption and decryption.

Problem (key distribution):

- The client must send the symmetric key to the server
- That happens over the same insecure network
- If the key is sent as-is, an attacker can steal it and decrypt all data

**Conclusion:** Symmetric encryption alone does not solve the problem.

## 4. Asymmetric Encryption to the Rescue

**Asymmetric encryption** uses a key pair:

- **Public key** → encrypts (can be shared openly)
- **Private key** → decrypts (never shared)

Flow:

1. Server generates a public–private key pair
2. Server sends **only its public key** to the client
3. Client generates a random **symmetric key** (session key)
4. Client encrypts the symmetric key using the server's public key
5. Server decrypts it using its private key

Now:

- Only the server can decrypt the symmetric key
- An attacker who intercepts it cannot decrypt it

Both sides now share the same symmetric key without ever sending it in the clear.

## 5. Fast Secure Communication

After the key exchange:

- The client encrypts all data using the symmetric key
- The server decrypts it using the same symmetric key

**Reason:** Symmetric encryption is much faster than asymmetric encryption, so it is used for the bulk data. Asymmetric encryption is used only to exchange the key.

## 6. The Major Hole: Man-in-the-Middle Attack

Problem: nothing proves that the public key really belongs to the server.

Attack flow:

1. Attacker intercepts the server's public key and sends their own public key to the client
2. Client encrypts the symmetric key using the attacker's public key
3. Attacker decrypts it using their own private key
4. Attacker opens a separate connection to the server using the server's real public key and a different symmetric key
5. Attacker reads or modifies the data, re-encrypting it for each side
6. Neither the client nor the server notices

**This is the classic Man-in-the-Middle (MITM) attack.**

## 7. The Fix: SSL/TLS Certificates

To prevent fake public keys, we use **certificates** (commonly called SSL certificates; SSL is the old name, and the protocol in use today is **TLS**).

### What the Server Does

1. Server generates its key pair and sends a certificate signing request (public key and domain name) to a trusted **Certificate Authority (CA)**, e.g., Let's Encrypt
2. The CA verifies that the requester controls the domain
3. The CA issues a **signed certificate**

The certificate contains:

- Server's public key
- Server's domain name
- Issuer and validity period
- CA's digital signature (a hash of the certificate data, signed with the CA's private key)

## 8. How the Client Verifies the Server

When a client connects, the server sends its **certificate**, which includes its public key.

Client verification:

1. Client checks the certificate issuer and follows the chain (often through intermediate CAs) up to a root CA
2. Root CA certificates are already installed in the OS or browser trust store
3. Client verifies the signature using the CA's public key
4. Client checks that the domain name matches, and that the certificate is not expired or revoked

Results:

- **Valid certificate** → the public key is genuine
- **Invalid certificate** → the connection fails, and browsers show a security warning

Why the attacker cannot beat this:

- They cannot forge the CA's signature without the CA's private key
- A real certificate stolen from the server is useless without the server's private key

## 9. Complete Secure Flow (Short Version)

This is the classic, simplified model:

1. Server sends its **certificate** (containing its public key)
2. Client verifies the certificate using the **CA's public key**
3. If valid, client encrypts a **new symmetric key** using the server's public key
4. Server decrypts the symmetric key using its private key
5. Both sides now share the same symmetric key
6. All further communication is encrypted with the symmetric key

## 10. Final Result

- The server's identity is verified
- The symmetric key is exchanged securely
- Data is encrypted, fast, and protected against tampering

**This is how HTTPS provides secure communication.**

## 11. Modern TLS Note: Forward Secrecy

The flow above (client encrypts a key with the server's public key) is the classic RSA-style exchange, simplified for learning. **TLS 1.3** uses an ephemeral Diffie–Hellman key exchange instead. The certificate's key only proves the server's identity, and a fresh shared secret is derived for every session. This gives **forward secrecy**: even if the server's private key leaks later, previously recorded traffic cannot be decrypted.

---

# WebAssembly (Wasm): Why It Exists and How It Is Used

## 1. JavaScript Performance Reality

JavaScript is excellent for:

- UI rendering
- Buttons, events, and user interactions
- DOM manipulation
- Browser APIs

Modern JavaScript engines are fast, but JavaScript is less suited to heavy, CPU-bound work, where performance can be less predictable:

- Pixel-by-pixel image processing
- Video/audio processing
- Complex mathematical computations
- Large data transformations

## 2. Why Other Languages Are Faster

Languages like **C, C++, Rust, and Go** often perform better for CPU-intensive tasks because they:

- Are compiled ahead of time to machine code
- Are statically typed
- Give more control over memory (C, C++, and Rust have no garbage collector; Go has one)
- Have predictable performance
- Have large ecosystems of optimized libraries

## 3. The Core Problem

Browsers **cannot run C, C++, Rust, or Go programs directly**.

So:

- We cannot ship native binaries to browsers
- We cannot replace JavaScript in the browser

## 4. The Solution: WebAssembly

Instead of rewriting everything in JavaScript:

- Write the **CPU-heavy logic** in C / C++ / Rust / Go
- **Compile (not transpile)** it into **WebAssembly (`.wasm`)** using a toolchain such as Emscripten (C/C++) or wasm-pack (Rust)
- Run the `.wasm` file inside the browser

## 5. What WebAssembly Is

**WebAssembly (Wasm)** is:

- A low-level, binary instruction format
- Designed to run **fast and safely** inside browsers at near-native speed
- Executed by the browser's engine (for example, V8 runs both JavaScript and Wasm)
- Sandboxed and secure

Important limitations:

- No direct access to the DOM
- No direct access to browser APIs
- No direct access to the OS, filesystem, or network

Wasm can only reach these through functions that JavaScript imports into it.

## 6. JavaScript and WebAssembly Interaction

JavaScript acts as the **controller**:

1. JavaScript loads the `.wasm` file (e.g., `fetch` + `WebAssembly.instantiateStreaming`)
2. JavaScript calls the exported WebAssembly functions
3. JavaScript passes data in (numbers directly; larger data through Wasm's linear memory)
4. WebAssembly performs the fast computation
5. WebAssembly returns the results
6. JavaScript updates the UI

The browser already knows how to execute `.wasm` files, so no plugin is needed.

## 7. Real Example: Photo Editor

### What JavaScript Handles

- UI rendering
- Buttons and menus
- Zoom, drag, and resize interactions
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

JavaScript can do this, but more slowly and less predictably.

## 8. Using WebAssembly for Heavy Work

1. Write the image-processing logic in **C / C++ / Rust**
2. Compile it to **WebAssembly**
3. Ship the `.wasm` file with the web app
4. Load it explicitly using JavaScript
5. Copy the image data (pixels) from JavaScript into Wasm memory
6. Perform the computation inside WebAssembly
7. Read the processed data back from Wasm memory in JavaScript
8. Update the image on the page using JavaScript

## 9. Execution Model Inside the Browser

The entire codebase is shipped to the browser:

- JavaScript → executed by the JS engine
- WebAssembly → compiled and executed by the engine's Wasm runtime

Both run **side by side** within the same engine, not replacing each other, and they communicate through the JavaScript API.

## 10. Browser Sandbox Model

### What Is the Browser Sandbox?

A **sandbox** is a restricted, isolated runtime environment controlled by the browser. Both JavaScript and WebAssembly run inside it.

### Security Rules

JavaScript:

- No direct OS access
- No direct filesystem access
- Network access only through browser APIs (e.g., `fetch`)

WebAssembly:

- Even more restricted than JavaScript
- No DOM access
- No browser API access
- Can touch only its own linear memory and the functions JavaScript imports for it

## 11. Sandbox Isolation

- Browsers isolate content using **multiple sandboxed processes**, per tab and per site (site isolation)
- Within one page, JavaScript and WebAssembly run in the same sandboxed process
- Each Wasm module has its own separate memory, which is isolated from the rest of the page's memory

## 12. Final Summary

- JavaScript remains the core language of the web
- WebAssembly does **not** replace JavaScript; it complements it for performance-critical work
- JavaScript handles the UI, events, and loading; WebAssembly handles heavy computation

---

# Program, Process, Threads, and CPU Execution

## Program, Process, and Memory

- Code stored on disk is a **program**.
- When the user launches it (e.g., by double-clicking), the OS creates a **process**. It maps the program's code into the process's virtual address space and sets up its memory regions. Pages are loaded from disk into RAM lazily, as they are needed.
- A process's virtual address space has four main regions:
  - **Code segment** (instructions, read-only)
  - **Global / static data**
  - **Heap**
  - **Stacks**

The same program file can create multiple processes. Each process has its own virtual address space and its own execution state (read-only code pages may be shared in physical RAM).

## Threads and Memory Sharing

If a process has multiple threads:

- The code segment, global/static data, and heap are **shared** by all threads
- Each thread gets its **own stack** (logically private, though it lives in the same address space)
- Each thread has its **own execution state**

**Execution state** = the exact point and condition where a thread was running, so the CPU knows which instruction to run next and with what data.

## Threads and Instruction Execution

- Once the process is running, instructions from the code segment are fetched from memory and executed by the CPU.
- A **thread** is the logical execution context that determines which sequence of instructions runs next.
- A thread is **not a physical component**; it is created and managed by the OS.
- A thread does **not move data**. It only stores execution context:
  - Program counter (instruction pointer)
  - Saved register state (including the stack pointer)
  - Its own stack (local variables and call frames)

### Data Flow vs Thread Role

- Data flows through hardware: RAM → CPU caches (L3 → L2 → L1) → registers
- Threads only define **which instruction runs next** on a CPU core

## Single-Threaded vs Multi-Threaded Processes

### Single-Threaded Application

- The process has one execution path
- If that thread blocks (I/O, sleep, wait), the process makes no progress

### Multi-Threaded Application

- The process has multiple execution paths
- All threads share the same code segment and heap
- Each thread has its own stack and execution state
- If one thread blocks, the others can continue

Important clarifications:

- Instructions are **not divided** between threads
- Each thread can execute **any instruction** in the same code segment

Each thread has:

- **1 program counter**
- **1 stack**
- **1 register set**

## OS Threads, Hardware Threads, and the CPU

- An **OS thread** is what the OS scheduler manages. When it is scheduled, its saved program counter and registers are loaded into the CPU.
- It runs on a **hardware thread** (logical processor) of a CPU core. It is not permanently bound to one, and the OS can move it between them.
- A **hardware thread** is a logical processor exposed by a core. The core keeps separate architectural state (program counter, registers) for each one, while sharing its execution units and caches.
- The number of hardware threads per core depends on CPU design (e.g., 1, or 2 with Intel Hyper-Threading).

## How Instructions Run on a Core

- An entire thread does **not** enter the CPU core. Its instructions are fetched using the program counter and flow through the core.
- Internally, the CPU may pipeline, reorder, or overlap instructions for performance, while preserving the program's results.
- **Without SMT:** a core runs one thread's instruction stream at a time. The OS switches threads by context switching.
- **With SMT (Hyper-Threading):** a core accepts two instruction streams and shares its execution units between them. Instructions from both can be in flight at the same time, but each hardware thread gets less than a full core's performance.

## Scheduling and Parallelism

- **Different cores:** true parallel execution
- **Same core, no SMT:** time-slicing through context switches (concurrent, not parallel)
- **Same core, with SMT:** partially parallel, because the hardware threads share execution resources

## What a Thread Does Not Contain

- A thread does **not** hold the program's code or shared data
- It has its own stack for local variables, but heap and global data live in the process's shared memory
- "A thread runs instructions" means the CPU executes instructions using that thread's saved state, and those instructions fetch data from RAM

Thread = **which instructions are running**, not where the program's data lives.

## OS Thread Execution State

An OS thread's **execution state** includes:

- Program counter
- Saved register values (including the stack pointer)
- Its stack

The OS keeps the saved state in kernel memory. It does not include the program's code or shared data.

## Context Switching

- When the scheduler stops a thread, the OS saves its execution state to memory
- When it assigns another thread to a core, the OS loads that thread's saved state into the CPU registers
- The CPU resumes execution from that exact point

## CPU Hardware Threads (SMT)

- A hardware thread is a logical execution slot inside a CPU core.
- It lets one core run multiple OS threads at once by sharing the core's execution resources.
- The OS threads can belong to the **same process** or **different processes**.
- Performance is limited by the shared resources.

---

# File I/O, Page Cache, and mmap() in Node.js

## read() vs mmap(): Who Decides

Once data is in the **page cache**, the OS does not choose between copying and mapping. The **application decides**:

- `read()` → the OS **copies** data from the page cache into the app's memory
- `mmap()` → the OS **maps** page cache pages into the process's address space

In Node.js, file reads (`fs.readFile`, `fs.read`, streams) use copy-based calls like `read()`, run on libuv's thread pool. Node.js has no built-in `mmap` API.

**One-sentence rule:**

- `read()` → copies file data into the app's memory
- `mmap()` → gives the app a memory address that maps directly to the file data in the page cache

## Normal File Read with read()

1. The app requests file data.
2. The OS reads the file from disk into the RAM **page cache** (if it is not already cached).
3. The OS copies the data from the page cache into the app's memory.
4. The app reads the data from its own memory.

## How mmap() Works

1. The app asks: "Don't copy the file. Give me a memory address that represents it."
2. The OS only reserves a virtual address range and records that it maps to the file. No data is copied, and the file may not be in RAM yet.
3. When the app touches the mapped memory, the CPU finds no valid mapping for that page and raises a **page fault**.
4. The OS handles the fault: it loads the data into the page cache (if it is not already there) and maps that page into the process's address space.
5. The CPU retries the instruction, and the app reads the data without knowing a fault happened.
6. Later accesses usually need no disk access and no copying, since the data is directly accessible in the page cache.

## How the CPU Gets the Data

Conceptually, the CPU computes on values held in **registers**. Even instructions with memory operands load the data internally first.

- The OS scheduler assigns an OS thread to a CPU core.
- The CPU executes that thread's instructions.
- When data is needed, the hardware automatically moves it from RAM through the caches (**L3 → L2 → L1**) into **registers**.
- Results go back through the caches and are written to RAM by the hardware.

This is fully **hardware-managed**. Neither Node.js nor the OS manages the caches manually.

## Node.js Example: Read, Modify, Write

```js
const fs = require("fs/promises");

async function main() {
  // Disk → page cache → Node.js memory
  const content = await fs.readFile("notes.txt", "utf8"); // "Hello World"

  // Modify in memory: the CPU does this work using registers
  const updatedData = content + "\nedited by nodejs";
  // updatedData: "Hello World\nedited by nodejs"
}
```

`fs.appendFile("notes.txt", "\nedited by nodejs")` is a shortcut that only appends and does not read the file first.

## Writing Back to Disk

```js
await fs.writeFile("notes.txt", updatedData);
```

- The OS copies the data from Node.js memory into the page cache (the pages are marked "dirty")
- The OS flushes the dirty pages to disk later (use `fsync` to force it)
- The file on disk becomes:

```
Hello World
edited by nodejs
```

## Sending an HTTP Response Instead of Writing to Disk

Scenario: the file is read and modified in Node.js memory, and we want to send it to an HTTP client without writing to disk.

Everything up to the modification is identical: disk → page cache → Node.js memory, with the CPU modifying data in registers.

What changes is the last step:

```js
res.end(updatedData); // Node http; Express also offers res.send()
```

### HTTP Response Flow

1. **Build the response:** Node.js prepares the HTTP headers and combines them with the body. The CPU does this work in memory.
2. **Copy to the kernel:** the data is copied from Node.js memory into the kernel's network (socket) buffer. This copy is normal in Node.js networking.
3. **Send:** the kernel's TCP/IP stack packages the data, and the NIC uses **DMA** to read it directly from RAM and send it to the client. The CPU does not copy the bytes to the NIC.

What does **not** happen:

- No disk write
- The file on disk is unchanged

The updated data exists only in RAM.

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

When Node.js sends modified file data as an HTTP response, it flows **RAM → CPU → RAM → NIC → client** and never goes back to disk.

## Important Truths

- Node.js never modifies disk files directly. It asks the OS through system calls.
- Conceptually, the CPU does the computation in registers, and the hardware writes results back to RAM
- Disk changes happen only when the OS flushes the page cache to disk

## writeFile vs res.end

The data is created and processed in memory first. `writeFile()` and `res.end()` only decide **where the already-modified data goes**.

```js
// To disk: overwrites the whole file, so pass the full updated content
await fs.writeFile("notes.txt", updatedData);

// To an HTTP client
res.end(updatedData);
```

- `writeFile`: Node.js memory → page cache → disk
- HTTP response: Node.js memory → kernel network buffer → NIC → client
