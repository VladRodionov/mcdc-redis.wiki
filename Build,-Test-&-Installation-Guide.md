
This document describes how to **build**, **test**, and **install** the MC/DC Redis module across macOS and Linux. It complements the main README.

---

## 1. Overview

MC/DC is a Redis module written in portable C11 and built using a standalone Makefile (no Autotools or CMake required). The build produces:

- `build/mcdc.so` – Release module
- `build-debug/mcdc.so` – Debug module
- Test binaries under `build-tests/`

MC/DC supports (was tested on) macOS ARM64/x86‑64 and Linux AMD64/ARM64. It may support other OS/Platform combinations in a future.

---

## 2. Build Requirements

### macOS
- Xcode Command Line Tools (`xcode-select --install`)
- `zstd` installed via Homebrew:
  ```bash
  brew install zstd
  ```

### Linux (Ubuntu/Debian)
- Build essentials:
  ```bash
  sudo apt update
  sudo apt install -y build-essential pkg-config zstd libzstd-dev
  ```

### Optional
- Python 3.9+ if running integration tests
- Redis 7+ for runtime tests

---

## 3. Build Targets

Clone and checkout the latest release (`0.2.1`)

```
git clone https://github.com/VladRodionov/mcdc-redis.git
cd mcdc-redis
git checkout 0.2.1
```

MC/DC uses a simple Makefile with two primary targets:

### Release Build (default)
```bash
make
```
Produces:
```
build/mcdc.so
```

### Debug Build
```bash
make debug
```
Produces:
```
build-debug/mcdc.so
```
Compiled with debug symbols and internal assertions.

### Clean
```bash
make clean
```

---

## 4. Running Unit Tests (C Smoke Tests)

MC/DC includes small ANSI‑C smoke tests that validate core compression logic (no Redis involved).

Run:
```bash
make test
```
This compiles and executes binaries under:
```
build-tests/
```

---

## 5. Running Integration Tests (Redis + pytest)

Integration tests validate:
- Command filter rewrites
- Compression/decompression correctness
- Async MGET/MSET/HMGET/HSET operations
- Dictionary handling (future)

### 5.1 Test Directory Layout
```
test/integration/
    conftest.py
    requirements.txt
    test_strings.py
    test_hashes.py
```

### 5.2 Virtual Environment Management
The Makefile automatically creates `.venv/` and installs dependencies.

Run:
```bash
make itest
```
This:
1. Builds MC/DC module
2. Creates `.venv/` (if missing)
3. Installs dependencies from `test/integration/requirements.txt`
4. Starts temporary Redis instances with MC/DC loaded
5. Runs pytest suite

### 5.3 Installing Dependencies Manually
If preferred:
```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r test/integration/requirements.txt
pytest test/integration
```

---

## 6. Installing MC/DC (Local Redis)

### 6.1 Loading Module Manually
```bash
redis-server --loadmodule ./build/mcdc.so cfg=./mcdc.conf
```
The module accepts a required argument:
- `cfg=<path>` — path to MC/DC configuration file

Example config:
```ini
# mcdc.conf
enable_comp=true
enable_dict=true
dict_dir=./dict-data
dict_size=1M
comp_level=3
min_comp_size=32
max_comp_size=256K

enable_training=true
retraining_interval=2h
min_training_size=0
ewma_alpha=0.20
retrain_drop=0.12
train_mode=fast
dict_retain_max=8

enable_sampling=true
sample_p=0.02
sample_window_duration=100
spool_dir=./samples
spool_max_bytes=64MB
enable_async_cmd=true
enable_string_filter=true
enable_hash_filter=true
```

### 6.2 Loading into Existing Redis Installation
#### redis.conf
Add:
```
loadmodule /path/to/mcdc.so cfg=/path/to/mcdc.conf
```
Restart Redis.

---

## 7. Installing MC/DC on Linux Servers

1. Build on a compatible machine (or use Docker/CI):
   ```bash
   make
   ```
2. Copy:
   - `build/mcdc.so`
   - `mcdc.conf`
   - Dictionary directory (optional)

3. Update Redis config:
   ```ini
   loadmodule /opt/mcdc/mcdc.so cfg=/opt/mcdc/mcdc.conf
   ```
4. Restart Redis service.

Systemd example:
```bash
sudo systemctl restart redis-server
```

---

## 8. Installing MC/DC on macOS

Homebrew Redis example:
```bash
brew services stop redis
redis-server --loadmodule $(pwd)/build/mcdc.so cfg=$(pwd)/mcdc.conf
```
Or add to `/opt/homebrew/etc/redis.conf`.

---

## 9. Troubleshooting

### Missing zstd
```
/usr/bin/ld: cannot find -lzstd
```
Install:
```bash
sudo apt install libzstd-dev
```

### Tests Fail / Redis Not Starting
Check module path:
```bash
echo $MCDC_MODULE_PATH
```

### macOS: "symbol not found" errors
Ensure Redis is started with:
```
redis-server --loadmodule build/mcdc.so cfg=./mcdc.conf
```

---
