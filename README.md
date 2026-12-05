# Alloc Dynamics — OS Memory Management Visualizer

> An interactive Operating System (OS) memory management simulation engine and web visualizer for **Contiguous Memory Allocation** (First Fit, Best Fit, Worst Fit) and **Page Replacement** (FIFO, LRU).

---

## 1. Project Overview (Non-Technical)

When an operating system runs programs, it has to decide **where in RAM to put them** and **what to keep in RAM when space runs out**. **Alloc Dynamics** turns those invisible OS decisions into an interactive visual dashboard.

### Concepts Visualized

1. **Contiguous Memory Allocation**
   - Imagine RAM as a row of empty parking spaces ("**memory holes**") of different sizes (measured in KB).
   - Each incoming program ("**process**", labeled `P0`, `P1`, `P2`, ...) asks for a single unbroken block of memory.
   - The OS chooses a hole using one of three strategies:
     - **First Fit**: Picks the *first* hole from the start that is big enough.
     - **Best Fit**: Picks the *smallest* hole that is still big enough (leaving the smallest leftover gap).
     - **Worst Fit**: Picks the *largest* available hole (leaving the biggest leftover gap).
   - **Fragmentation**:
     - **Internal Fragmentation**: In this simulator, tracked as the sum of leftover space created each time a hole is split by an allocation.
     - **External Fragmentation**: Free memory that exists across remaining holes, but cannot satisfy one or more waiting processes because no single hole is large enough.

2. **Page Replacement (Paging)**
   - Instead of requiring one giant contiguous block, modern OSes divide RAM into fixed-size slots called **Frames** (`F0`, `F1`, ...) and load small chunks of programs called **Pages**.
   - As a program accesses a sequence of page numbers (the **Page Reference String**):
     - **Page Hit**: The requested page is already in a RAM frame (fast, no disk read needed).
     - **Page Fault**: The page is not in RAM and must be loaded. If all frames are full, one existing page must be evicted (**replaced**) using a replacement policy:
       - **FIFO (First-In-First-Out)**: Evicts the page that has been in RAM the longest.
       - **LRU (Least Recently Used)**: Evicts the page that has gone the longest without being accessed.

### Features & User Workflows

- **Contiguous Allocation Tab**:
  - Choose `First Fit`, `Best Fit`, or `Worst Fit`.
  - Enter comma-separated initial memory hole sizes in KB (e.g., `100, 500, 200`).
  - Dynamically add or remove process requests (`P0`, `P1`, ...) with sizes in KB.
  - View summary stat cards (`Total Memory`, `Allocated`, `Free`, `Processes`), a color-coded proportional **Memory Map** bar with starting addresses and legend, an **Allocation Details** table, **Internal & External Fragmentation** cards, **Remaining Memory Holes** chips, and **Unallocated Processes** chips.
- **Page Replacement Tab**:
  - Choose `FIFO` or `LRU`.
  - Set the number of RAM frames (`1–32`) and a comma-separated page reference string (e.g., `1, 2, 3, 4, 1`).
  - View summary stat cards (`Page Faults`, `Page Hits`, `Total Steps`, `Frames`).
  - Step through the simulation interactively using **Next Step**, **Reset**, and **All**, watching the live RAM frame boxes flash red on **Fault** or green on **Hit**, alongside a step-by-step trace table.

---

## 2. Tech Stack & Dependencies

| Layer | Technology / Library | Version / Standard | Purpose |
| :--- | :--- | :--- | :--- |
| **Simulation Engine** | C (`engine/engine.c`) | C99 (`-std=c99`) | Core memory allocation & paging algorithms; CLI interface outputting JSON to `stdout`. |
| **Build Tooling** | GCC + GNU Make (`engine/Makefile`) | `gcc` with `-Wall -Wextra -O2 -std=c99` | Compiles `engine.c` into `engine` (POSIX) or `engine.exe` (Windows). |
| **Middleware Server** | Python 3 + Flask (`server/app.py`, `server/requirements.txt`) | `flask>=3.0` | Serves static frontend files, validates JSON requests, invokes the C engine via `subprocess.run`, and returns JSON. |
| **Frontend UI** | HTML5, CSS3, Vanilla ES6+ JavaScript (`frontend/`) | No build step / no JS frameworks | Dark-theme glassmorphic UI, form validation, Fetch API calls to `/simulate`, and DOM visualizations. |
| **Typography** | Google Fonts (`Inter`, `JetBrains Mono`) | Loaded via CDN in `frontend/index.html` | Sans-serif UI text and monospace numeric/address/table cells. |

> **Note**: `.gitignore` contains a standard Node.js/bundler ignore template, though the current codebase uses no Node.js packages or frontend build tools.

---

## 3. System Architecture & Data Flow

The application runs as a 3-tier local stack:

```mermaid
flowchart LR
    User["User Browser (frontend/index.html + script.js)"] -->|"POST /simulate (JSON)"| Flask["Flask Server (server/app.py :5000)"]
    Flask -->|"Validates input & spawns subprocess (5s timeout)"| Engine["C Engine Binary (engine/engine or engine.exe)"]
    Engine -->|"Writes simulation JSON to stdout"| Flask
    Flask -->|"Returns HTTP 200/400/500 JSON"| User
    User -->|"Serves static HTML/CSS/JS"| Flask
```

1. **Static Serving**: Opening `http://localhost:5000/` hits `serve_index()` in `server/app.py`, which serves `frontend/index.html`. Browser requests for `style.css` and `script.js` are handled by `serve_static(filename)`.
2. **Simulation Request**: Submitting either form in `frontend/script.js` validates inputs client-side and sends a `POST /simulate` JSON request to Flask.
3. **Middleware Validation & Execution**: `simulate()` in `server/app.py` checks that the compiled engine binary exists, validates all fields (`mode`, `algorithm`, `holes`/`requests` or `frames`/`sequence`), constructs CLI flags, and runs the C binary with a 5-second timeout.
4. **C Engine Computation**: `engine/engine.c` parses CLI flags via `getopt_long`, runs either `simulate_contiguous()` or `simulate_paging_fifo()` / `simulate_paging_lru()`, and prints a single-line JSON object to `stdout`.
5. **Rendering**: Flask parses the JSON and relays it to the browser, where `renderContigResult()` or `renderPagingResult()` updates the DOM.

---

## 4. Complete Codebase Map (File-by-File Reference)

### Directory Tree

```text
alloc_dynamics/
├── .gitignore                  # Standard Node.js/web build & log ignore rules
├── README.md                   # Project documentation (this file)
├── engine/
│   ├── Makefile                # GCC build rules and TC-01..TC-06 CLI test suite
│   ├── engine.c                # C99 simulation engine (contiguous allocation + paging)
│   ├── engine                  # Pre-built POSIX binary
│   └── engine.exe              # Pre-built Windows binary
├── server/
│   ├── requirements.txt        # Python dependency (flask>=3.0)
│   └── app.py                  # Flask static server & /simulate subprocess bridge
└── frontend/
    ├── index.html              # Two-tab dashboard markup (Contiguous & Paging)
    ├── script.js               # Client validation, /simulate fetch, DOM rendering & step playback
    └── style.css               # Dark-theme CSS variables, layout, animations & process colors
```

---

### `engine/engine.c` (621 lines)

Standalone C99 CLI program that runs one simulation per invocation and prints JSON to `stdout`.

- **Compile-time Limits**:
  - `MAX_HOLES = 64`
  - `MAX_SEGMENTS = 256` (holes + allocated blocks combined)
  - `MAX_REQUESTS = 64`
  - `MAX_SEQUENCE = 256`
  - `MAX_FRAMES = 32`
- **Enums & Structs**:
  - `Mode`: `MODE_NONE`, `MODE_CONTIGUOUS`, `MODE_PAGING`
  - `Algorithm`: `ALGO_NONE`, `ALGO_FIRST`, `ALGO_BEST`, `ALGO_WORST`, `ALGO_FIFO`, `ALGO_LRU`
  - `Segment`: `{ int start; int size; int is_free; int proc_id; }`
  - `AllocResult`: `{ int proc_id; int size; int allocated; int address; int hole_used; int leftover; }`
- **Input & JSON Helpers**:
  - `parse_int_list(str, out, max_count)`: Parses comma-separated integers using `strtol`; returns count or `-1` on invalid characters.
  - `validate_positive(arr, n)`: Ensures every element is `> 0`.
  - `json_int_array(arr, n)` & `json_error(msg)`: Prints JSON arrays or `{"error":"..."}` to `stdout`.
- **Module A — Contiguous Memory Allocation**:
  - `segments[MAX_SEGMENTS]` and `num_segments`: Global array representing the linear memory map.
  - `init_segments(holes, num_holes)`: Places initial free holes sequentially starting at address `0`.
  - `insert_segment_after(pos, seg)`: Shifts elements right to insert a leftover hole after splitting.
  - `find_hole(algo, size)`:
    - `ALGO_FIRST`: First free segment with `size >= requested`.
    - `ALGO_BEST`: Free segment with smallest `size >= requested` (initialized with `__INT_MAX__`).
    - `ALGO_WORST`: Free segment with largest `size >= requested`.
  - `allocate_process(algo, proc_id, size)`: Marks the chosen segment as allocated (`is_free = 0`) and, if `leftover > 0`, inserts a new free `Segment` immediately after it at `start + size`.
  - `simulate_contiguous(algo, holes, num_holes, requests, num_requests)`: Allocates `P0..P(n-1)` in order, computes `total_memory`, `total_allocated`, `total_free`, `internal_fragmentation` (sum of `leftover` from each successful allocation), `external_fragmentation` (`total_free` if `num_unallocated > 0`, else `0`), and prints JSON containing `mode`, `algorithm`, `total_memory`, `holes_initial`, `allocations`, `unallocated`, `memory_map`, `holes_remaining`, `total_allocated`, `total_free`, `internal_fragmentation`, `external_fragmentation`, `num_unallocated`, `unallocated_demand`.
- **Module B — Page Replacement**:
  - `simulate_paging_fifo(num_frames, sequence, seq_len)`: Tracks `frames[]` and `load_order[]` (step index when loaded). On fault when full, replaces the frame with minimum `load_order[f]`.
  - `simulate_paging_lru(num_frames, sequence, seq_len)`: Tracks `frames[]` and `last_used[]` (updated on both hits and faults). On fault when full, replaces the frame with minimum `last_used[f]`.
  - Both output JSON containing `mode`, `algorithm`, `num_frames`, `sequence`, `steps` (array of `{page, frames, fault, replaced}`), `total_faults`, and `total_hits`.
- **CLI Entry Point (`main`)**:
  - Uses `getopt_long` for `--mode` (`-m`), `--algo` (`-a`), `--holes` (`-h`), `--requests` (`-r`), `--frames` (`-f`), `--sequence` (`-s`), and `--help` (`-?`).
  - Returns exit code `0` on success, `1` with JSON error on invalid/missing arguments.

---

### `engine/Makefile` (59 lines)

- `CC = gcc`, `CFLAGS = -Wall -Wextra -O2 -std=c99`, `TARGET = engine`, `SRC = engine.c`.
- Targets:
  - `all` / `engine`: Compiles `engine.c` into `engine`.
  - `clean`: Runs `rm -f engine`.
  - `test`: Runs `TC-01` through `TC-06` against `./engine`.

---

### `server/requirements.txt` (1 line)

- Specifies `flask>=3.0`.

---

### `server/app.py` (220 lines)

Flask middleware bridging `frontend/` and `engine/`.

- **Binary & Static Path Resolution**:
  - `ENGINE_BIN`: Resolves `../engine/engine.exe` when `os.name == 'nt'`, otherwise `../engine/engine`.
  - `FRONTEND_DIR`: Resolves `../frontend`.
- **Routes**:
  - `GET /` (`serve_index`): Serves `frontend/index.html`.
  - `GET /<path:filename>` (`serve_static`): Serves static assets (`style.css`, `script.js`).
  - `POST /simulate` (`simulate`):
    - Verifies `ENGINE_BIN` exists (returns HTTP `500` if missing).
    - Validates `mode` (`'contiguous'` or `'paging'`).
    - For `contiguous`: validates `algorithm` in `('first', 'best', 'worst')`, `holes` (`min_val=1, max_len=64`), `requests` (`min_val=1, max_len=64`).
    - For `paging`: validates `algorithm` in `('fifo', 'lru')`, `frames` (`1..32`), `sequence` (`min_val=0, max_len=256`).
    - Invokes `subprocess.run(cmd, capture_output=True, text=True, timeout=5)`.
    - Returns engine JSON (`200`), engine JSON errors (`400`), or timeout/crash errors (`500`).
- **Validation Helpers**:
  - `validate_int_list(data, key, min_val=None, max_len=256)`: Accepts either a JSON array or comma-separated string.
  - `validate_positive_int(data, key, max_val=None)`: Validates positive integer bounds.
- **Entry Point**: Runs `app.run(host='0.0.0.0', port=5000, debug=True)`.

---

### `frontend/index.html` (284 lines)

Single-page dashboard with two panels controlled by `#tab-nav`:

- **Header (`#app-header`)**: Displays `Memory Manager` / `OS Simulation Engine` (note: `.bg-grid`, `.logo-icon`, `.header-badges`, and `#app-footer` are present as commented-out markup).
- **Tab Navigation (`#tab-nav`)**:
  - `#tab-contiguous` (`data-tab="contiguous"`) -> shows `#panel-contiguous`.
  - `#tab-paging` (`data-tab="paging"`) -> shows `#panel-paging`.
- **Contiguous Panel (`#panel-contiguous`)**:
  - **Configuration (`#form-contiguous`)**: `#contig-algo` (`first`, `best`, `worst`), `#contig-holes` (comma-separated KB), `#process-list` (dynamic `.process-row` inputs starting with `P0`), `#btn-add-process`, `#btn-contig-run`.
  - **Results (`#contig-results-card`)**: `#contig-placeholder`, `#contig-result` containing `#contig-stats`, `#contig-memory-bar`, `#contig-memory-labels`, `#contig-legend`, `#contig-alloc-table` (`#contig-alloc-body`), `#contig-frag-row`, `#contig-holes-chips`, `#contig-unalloc-section` (`#contig-unalloc-chips`), and `#contig-error-banner`.
- **Paging Panel (`#panel-paging`)**:
  - **Configuration (`#form-paging`)**: `#paging-algo` (`fifo`, `lru`), `#paging-frames` (`1–32`), `#paging-sequence` (comma-separated page numbers), `#btn-paging-run`.
  - **Results (`#paging-results-card`)**: `#paging-placeholder`, `#paging-result` containing `#paging-stats`, `#paging-step-controls` (`#btn-step-reset`, `#step-indicator`, `#btn-step-next`, `#btn-step-all`), `#paging-frames-visual`, and `#paging-table` (`#paging-table-head`, `#paging-table-body`).

---

### `frontend/script.js` (680 lines)

- **Tab Switching**: Toggles `.active` on `.tab` buttons and `.panel` sections.
- **Utilities**: `parseIntList(str)` (non-negative integers only), `showError`/`clearError`, `setInvalid`/`clearInvalid`, `statCard`, `PROC_COLORS` (8-color cycle) & `procColor(id)`.
- **Dynamic Process List**: `addProcessRow()`, `renumberProcesses()`, `updateRemoveButtons()`, `getProcessSizes()`.
- **Contiguous Simulation & Rendering**:
  - `formContig` submit handler -> `POST /simulate` -> `renderContigResult(data)` or `renderContigError(msg)`.
  - `renderMemoryMap(data)`: Renders proportional `.mem-block` elements (`Math.max(pct, 2.5)%` width), `.mem-label` starting addresses, and `#contig-legend`.
  - `renderAllocTable(data)`, `renderFragmentation(data)`, `renderHolesChips(data)`, `renderUnallocated(data)`.
- **Paging Simulation & Step Playback**:
  - Global state: `pagingData`, `currentStep`.
  - `formPaging` submit handler -> `POST /simulate` -> `renderPagingResult(data)` or `renderPagingError(msg)`.
  - `renderFramesVisual(numFrames, stepData)` & `updateFrames(stepData, prevFrames)`: Animates `.frame-box` elements with `.fault` or `.hit` classes.
  - `buildPagingTable(data)`, `hideAllStepRows()`, `showStepsUpTo(stepNum)`, `updateStepIndicator()`.
  - Button handlers for `#btn-step-next`, `#btn-step-reset`, and `#btn-step-all`.
- **Real-time Input Validation**: `input` listeners on `contig-holes`, `paging-frames`, and `paging-sequence` clear error states on edit.

---

### `frontend/style.css` (1192 lines)

- **Design Tokens (`:root`)**: Dark background (`--bg-primary: #0a0e17`), glassmorphic cards (`--bg-card`), indigo accent (`--accent: #6366f1`), semantic status colors (`--green`, `--red`, `--amber`, `--cyan`, `--purple`), typography (`--font-sans`, `--font-mono`), spacing, radii, and transitions.
- **Component Styles**: Floating background glows (`.bg-glow-1`, `.bg-glow-2`), sticky blurred header, 2-column responsive `.panel-grid` (`340px 1fr`, collapsing at `<= 900px`), `.memory-bar` and `.mem-block.proc-0`..`proc-7` gradients, `.frame-box.fault` (`fault-flash`) and `.frame-box.hit` (`hit-flash`) animations, `.frag-card.internal` / `.external`, `.chip-hole` / `.chip-unalloc`, and mobile breakpoints (`<= 640px`).

---

## 5. Getting Started

### Prerequisites

- **GCC** (with POSIX `<getopt.h>`, e.g., GCC on Linux/macOS or MinGW-w64 on Windows) and **Make** (optional if compiling manually).
- **Python 3** with `pip`.

### 1. Build the C Engine

Pre-built binaries (`engine/engine` and `engine/engine.exe`) are included in the repository. To rebuild from source:

```bash
# Linux / macOS
cd engine
make
```

```powershell
# Windows (MinGW GCC)
cd engine
gcc -Wall -Wextra -O2 -std=c99 -o engine.exe engine.c
```

### 2. Install Python Dependencies & Start the Server

```bash
cd server
pip install -r requirements.txt
python app.py
```

The server starts at **`http://localhost:5000`**. Open that URL in your browser.

> **Important**: Do **not** open `frontend/index.html` directly via `file://`—the frontend sends `POST /simulate` requests to the Flask server, which will fail without `server/app.py` running.

### 3. Standalone Engine CLI Usage (Optional)

```bash
# Contiguous allocation
./engine/engine --mode contiguous --algo best --holes 100,500,200 --requests 150,80

# Page replacement
./engine/engine --mode paging --algo lru --frames 3 --sequence 7,0,1,2
```

---

## 6. Testing & Verification

### Automated Engine CLI Tests (`engine/Makefile`)

Run the built-in test suite (on Linux/macOS or MSYS/Git Bash with `make`):

```bash
cd engine
make test
```

This executes 6 test cases directly against `./engine`:

| Test ID | Command / Inputs | Expected Behavior |
| :--- | :--- | :--- |
| **TC-01** | `--mode contiguous --algo best --holes 100,500,200 --requests 150` | Allocates in `200K` hole, `leftover = 50` |
| **TC-02** | `--mode contiguous --algo worst --holes 100,500,200 --requests 150` | Allocates in `500K` hole, `leftover = 350` |
| **TC-03** | `--mode paging --algo fifo --frames 3 --sequence 1,2,3,4,1` | Page `4` replaces Page `1` |
| **TC-04** | `--mode paging --algo lru --frames 3 --sequence 1,2,1,3,4` | Page `4` replaces Page `2` (`1` was used recently) |
| **TC-05** | `--mode contiguous --algo best --holes abc,xyz --requests 150` | Returns `{"error":"Invalid holes list"}` and exits non-zero |
| **TC-06** | `--mode contiguous --algo best --holes 100,500,200 --requests 150,80,400` | Multi-process Best Fit allocation |

### Manual End-to-End Verification

1. Start `python server/app.py` and open `http://localhost:5000`.
2. **Contiguous Tab**: Enter holes `100, 500, 200`, add processes `150`, `80`, `400`, select **Best Fit**, and click **Run Simulation**. Verify the memory map bar, allocation table, fragmentation cards, and remaining holes render without errors.
3. **Paging Tab**: Enter `3` frames, sequence `1, 2, 1, 3, 4`, select **LRU**, click **Run Simulation**, and verify **Next Step**, **All**, and **Reset** update the frame boxes and table rows.
4. **Validation**: Enter non-numeric text (e.g., `abc`) in Memory Holes or Page Reference String and confirm inline red error messages appear before any network request is sent.

---

## 7. Developer Editing Guide

### Recipe 1: Add a New Contiguous Allocation Algorithm (e.g., `next` / Next Fit)

1. **`engine/engine.c`**:
   - Add `ALGO_NEXT` to `typedef enum { ... } Algorithm;`.
   - Update `find_hole(Algorithm algo, int size)` to handle `case ALGO_NEXT:` (note: if tracking last-allocated index across requests, reset it inside `simulate_contiguous()`).
   - Update `algo_name` ternary in `simulate_contiguous()` and option parsing in `main()` (`case 'a':` and the `mode == MODE_CONTIGUOUS` check).
   - Rebuild `engine` / `engine.exe`.
2. **`server/app.py`**:
   - Add `'next'` to `if algo not in ('first', 'best', 'worst'):` inside `simulate()`.
3. **`frontend/index.html`**:
   - Add `<option value="next">Next Fit</option>` inside `#contig-algo`.
4. **`frontend/script.js`**:
   - Add `next: 'Next Fit'` to `algoNames` in `renderContigResult()`.

### Recipe 2: Add a New Page Replacement Algorithm (e.g., `optimal`)

1. **`engine/engine.c`**:
   - Add `ALGO_OPTIMAL` to `Algorithm`.
   - Implement `simulate_paging_optimal(int num_frames, int *sequence, int seq_len)` matching the JSON schema of `simulate_paging_fifo()` / `simulate_paging_lru()`.
   - Update `main()` (`case 'a':`, `mode == MODE_PAGING` validation, and dispatch).
   - Rebuild `engine` / `engine.exe`.
2. **`server/app.py`**:
   - Add `'optimal'` to `if algo not in ('fifo', 'lru'):` inside `simulate()`.
3. **`frontend/index.html`**:
   - Add `<option value="optimal">Optimal</option>` inside `#paging-algo`.
4. **`frontend/script.js`**:
   - Add `optimal: 'Optimal'` to `algoNames` in `renderPagingResult()`.

### Recipe 3: Adjust Limits, Colors, or Visualizations

- **Capacity Limits**: Must be updated in **both** `engine/engine.c` (`MAX_HOLES`, `MAX_SEGMENTS`, `MAX_REQUESTS`, `MAX_SEQUENCE`, `MAX_FRAMES`) and `server/app.py` (`validate_int_list(..., max_len=...)` and `validate_positive_int(..., max_val=...)`), plus `frontend/index.html` (`max="32"` on `#paging-frames`) and `frontend/script.js` (`frames > 32`).
- **Process Colors**: Update `PROC_COLORS` in `frontend/script.js` (used for the legend swatches) **and** `.mem-block.proc-0` through `.mem-block.proc-7` in `frontend/style.css` (used for the memory bar blocks).

### Known Gotchas

- **GCC Dependency (`__INT_MAX__` & `<getopt.h>`)**: `engine/engine.c` uses `__INT_MAX__` in `find_hole()` and `<getopt.h>` in `main()`. Compile with GCC or MinGW-w64; MSVC does not provide `<getopt.h>` out of the box.
- **`Makefile` `clean` on Windows**: `make clean` runs `rm -f engine`, which does not remove `engine.exe` on Windows.
- **Internal Fragmentation Definition**: In `simulate_contiguous()` (`engine/engine.c`), `internal_fragmentation` is accumulated as the sum of `leftover` from every allocation, even though that `leftover` is also inserted back into `segments[]` as a free hole for subsequent processes.
- **Flask `debug=True` & Host Binding**: `server/app.py` binds to `0.0.0.0:5000` with `debug=True`. Change this before deploying outside a local machine.

---

## Output & Screenshots

### Alloc Dynamics — Best Fit Memory Map & Fragmentation
Interactive Best Fit contiguous memory allocation run showing Memory Map bar, Allocation Details table, and Internal/External Fragmentation metrics.

![Alloc Dynamics — Best Fit Memory Map & Fragmentation](screenshots/output.png)
