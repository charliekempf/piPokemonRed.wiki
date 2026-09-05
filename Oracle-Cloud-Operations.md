# Oracle Cloud Operations and Agent Handoff

Published from the [repository operations guide](https://github.com/charliekempf/piPokemonRed/blob/main/docs/oracle_cloud.md). The tracked guide remains the authority for this handoff.

## Audited deployment: 2026-09-05

The Oracle VM is prepared for canonical headless charting. This is a dated
operational snapshot; confirm the host and running processes before operating it.

| Component | Verified state |
| --- | --- |
| OS | Ubuntu 24.04 ARM64 (aarch64) |
| Compute | 2 OCPUs; 11 GiB usable RAM; no swap |
| Storage | Approximately 145 GiB filesystem |
| Python | 3.12.3, virtual environment `.venv` |
| Emulator | PyBoy 2.7.0 |
| Checkout | `/home/ubuntu/piPokemonRed`, commit `35273ab9a109d9ecf7467e37e097ef9f0c7c52c5`, clean at audit |
| Validation | Server pytest: 262 passed, 59 skipped; documentation check passed |
| Processes | No headless runner or reviewer active at audit |

The ROM, billion-digit stream, and progression world/distance cache are present.
Benchmark runs are retained under ignored `runs/oracle_benchmark_*` directories.
Their manifests bind the smaller `data/pi_1m_digits.txt`; do not resume them
with the billion-digit file. Start a production run using the full file.
No persistent service or automatic restart has been configured by this handoff.

## Connect and prepare a fresh checkout

On Windows, set these session variables from the current OCI console and the
local ignored key location. The live IP and key filename are intentionally absent
from tracked documentation. Keys can remain under ignored `tools/oci/`.

```powershell
$OCI_HOST = '<current-public-ip>'
$OCI_KEY = '<absolute-path-to-private-key>'
ssh -i $OCI_KEY "ubuntu@$OCI_HOST"
```

For a fresh Ubuntu server, run the following in its SSH shell. Skip cloning if
the checkout already exists; inspect `git status --short` and use
`git pull --ff-only` from a clean checkout when an update is needed.

```bash
sudo apt-get update
sudo apt-get install -y git curl python3-venv python3-dev python3-tk build-essential
git clone https://github.com/charliekempf/piPokemonRed.git /home/ubuntu/piPokemonRed
cd /home/ubuntu/piPokemonRed
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip install pytest
.venv/bin/python scripts/manage_project_docs.py --check
```

The headless recorder imports shared analysis code that imports Tkinter;
`python3-tk` is needed even without opening a GUI. CUDA estimation remains a
separate workflow; this ARM server deployment is for PyBoy.

## Ignored runtime assets

Run commands from the repository root. Required inputs are:

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb` | 1,048,576 | `5ca7ba01642a3b27b0cc0b5349b52792795b62d3ed977e98a09390659af96b7b` |
| `data/pi_1b_digits.txt` | 1,000,000,000 | `edc4e3ad311ff0db8188512f53bc7d382c7ed0256a9d0686ac156af3ea8725f6` |

Upload the legally obtained ROM and existing compatible analysis assets from
the local repository using PowerShell:

```powershell
scp -i $OCI_KEY 'roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb' "ubuntu@${OCI_HOST}:/home/ubuntu/piPokemonRed/roms/"
scp -i $OCI_KEY results/progression_world.json results/progression_distance_cache.json "ubuntu@${OCI_HOST}:/home/ubuntu/piPokemonRed/results/"
```

The two analysis files are ROM-derived ignored assets used for distance charts.
Their hashes are not pinned here; use compatible files from the same project
version, or follow [progression observation](https://github.com/charliekempf/piPokemonRed/blob/main/docs/progression_gates.md) to rebuild
them. A source-only clone does not provide the world database. Keep all ROMs,
digits, caches, checkpoints and archives outside Git.

### Download the billion-digit stream directly

The [MIT SIPB source](https://stuff.mit.edu/afs/sipb/contrib/pi/pi-billion.txt)
was downloaded directly to the VM. Its 1,000,000,002 bytes contain `3.` followed
by one billion decimal places. The program's dataset is exactly one billion
digit characters: the leading `3` and the next 999,999,999 digits.

On a fresh server, download and normalize with the following streaming procedure.
It refuses an existing destination and verifies the complete normalized hash
before publishing the file. It retains the raw download if validation fails.

```bash
cd /home/ubuntu/piPokemonRed
test ! -e data/pi_1b_digits.txt && \
curl --fail --location --retry 5 --continue-at - \
  --output data/pi-billion.source.tmp \
  https://stuff.mit.edu/afs/sipb/contrib/pi/pi-billion.txt
python3 - <<'PY'
from pathlib import Path
import hashlib
import os

source = Path('data/pi-billion.source.tmp')
target = Path('data/pi_1b_digits.txt')
temporary = Path('data/pi_1b_digits.txt.tmp')
expected = 'edc4e3ad311ff0db8188512f53bc7d382c7ed0256a9d0686ac156af3ea8725f6'
if target.exists():
    raise SystemExit('Destination already exists; verify it rather than replacing it.')
if source.stat().st_size != 1_000_000_002:
    raise SystemExit('Unexpected source size')
digest = hashlib.sha256()
with source.open('rb') as reader, temporary.open('wb') as writer:
    if reader.read(2) != b'3.':
        raise SystemExit('Unexpected source prefix')
    writer.write(b'3')
    digest.update(b'3')
    remaining = 999_999_999
    while remaining:
        chunk = reader.read(min(8 * 1024 * 1024, remaining))
        if not chunk or not chunk.isdigit():
            raise SystemExit('Truncated or invalid digit stream')
        writer.write(chunk)
        digest.update(chunk)
        remaining -= len(chunk)
    tail = reader.read()
    if len(tail) != 1 or not tail.isdigit():
        raise SystemExit('Unexpected source remainder')
    writer.flush()
    os.fsync(writer.fileno())
if temporary.stat().st_size != 1_000_000_000 or digest.hexdigest() != expected:
    raise SystemExit('Normalized dataset failed verification')
temporary.rename(target)
source.unlink()
print(target, digest.hexdigest())
PY
```

Verify installed inputs without replacing them:

```bash
sha256sum data/pi_1b_digits.txt 'roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb'
git check-ignore data/pi_1b_digits.txt roms/*.gb results/progression_world.json
```

## Start, inspect, stop and resume

First inspect `pgrep -af '[r]un_pi_pyboy.py'` and avoid a second writer for the
same run. The default tracked config resolves to `runs/super_stride/` in a
clean checkout. Launch from the repository root:

```bash
.venv/bin/python -u scripts/run_pi_pyboy.py \
  --config config/super_stride.json --run-name super_stride \
  --digits data/pi_1b_digits.txt --checkpoint-digits 1000000
```

The runner starts from reset if no compatible checkpoints exist and otherwise
resumes its latest checkpoint. Its constructor keeps `sound_emulated=True`;
audio output is suppressed. Do not override input timing or manifest settings.
`--fresh` deletes generated run state. A manifest mismatch must be resolved
without bypassing provenance; legacy adoption requires an independent audit.

For execution that survives SSH disconnection, use this instead of the foreground
command (one writer only):

```bash
mkdir -p logs
nohup .venv/bin/python -u scripts/run_pi_pyboy.py \
  --config config/super_stride.json --run-name super_stride \
  --digits data/pi_1b_digits.txt --checkpoint-digits 1000000 \
  >> logs/super_stride.log 2>&1 < /dev/null &
```

This survives logout but does not restart after VM reboot or process failure.
The runner loads the digit text into each process, so include roughly 1 GB per
runner for the input alone when budgeting memory; monitor RAM and disk usage.
Per-input HDF5 recording is enabled by default and grows throughout the run.

```bash
pgrep -af '[r]un_pi_pyboy.py'
tail -n 30 logs/super_stride.log
.venv/bin/python -m json.tool runs/super_stride/progress.json
df -h .
free -h
```

`progress.json` is atomically replaced after each completed chunk of at most
10,000 digits (also bounded by the checkpoint interval). It reports
`digits_consumed`, `elapsed_seconds`, `effective_digits_per_second`,
`effective_fps`, and `last_state`. This is periodic file-based status, not a
live RPC; it may be absent during startup and remain after process exit.
At approximately 117 digits/s, a 10,000-digit refresh takes about 85 seconds.
Console progress appears at checkpoints; `-u` prevents redirected output buffering.

For a planned foreground stop, use Ctrl+C. For a background process, select its
exact PID from the command-line listing above, verify that it belongs to this
runner/run, and send `kill -TERM <runner-pid>`. Do not kill unrelated Python
processes or the reviewer. The runner does not checkpoint automatically on
termination; uncheckpointed work must be replayed. Ordinary resume loads the
last saved checkpoint, even if `progress.json` or the HDF5 archive is ahead.
Prefer a completed checkpoint boundary when stopping. Restart with the same
launch command and original manifest-bound assets. A million-digit interval
can mean hours between durable savestates; choose any shorter interval before
launching if that recovery cost is unsuitable.

### Multiple runners

Each concurrent process needs a distinct **resolved run directory**, with its
own `input_config.json`, `run_manifest.json`, `checkpoints/`, `progress.json`,
screenshots and `progression_distance_v2.h5`. Shared ROM/digit inputs are read-only.
Reviewer seek simulation must use a separate process from the headless writer.

At the audited commit, `resolve_configured_run_name` derives the directory from
the config's display name; changing `--run-name` alone does **not** isolate it.
An incompatible existing stored config can also cause a suffix to be selected.
Inspect the resolved directory before assuming the status path.

For two distinct tracked trajectories on a clean checkout, use the Super Stride
command above plus the following, which resolves to `runs/simple_stride/`:

```bash
nohup .venv/bin/python -u scripts/run_pi_pyboy.py \
  --config config/simple_stride.json --run-name simple_stride \
  --digits data/pi_1b_digits.txt --checkpoint-digits 1000000 \
  >> logs/simple_stride.log 2>&1 < /dev/null &
```

Two identical deterministic runs duplicate work. For an intentional replication
experiment, isolation requires separately named configs as well as distinct
run names; preserve the tracked mapping/timing and audit the resulting manifests.
Do not launch two copies of the same config into a shared checkout's run directory.

## Audited one-versus-two-runner benchmark

Each process replayed the same 20,000-digit Super Stride prefix from reset using
the one-million-digit file, advancing 782,170 frames. Config display names were
changed solely to isolate benchmark directories. Warm single-run timing is the
comparison baseline; the initial cold run was approximately 115 digits/s.

| Workload | Digits/s per process | FPS per process |
| --- | ---: | ---: |
| Warm single | 117.1946 | 4,583.31 |
| Concurrent A | 116.7100 | 4,564.35 |
| Concurrent B | 116.8402 | 4,569.44 |

Mean per-run throughput fell about 0.36%; combined throughput was approximately
233.55 digits/s, or 1.99 times the single-run rate. All four saved final states
had SHA-256 `4a015e1e3658b6f7640246a38466a89ca7785f8b62cf79a243a0da9ddabf54c8`.
Evidence is in ignored `runs/oracle_benchmark_*/progress.json` and checkpoints;
temporary configs/logs were under `/tmp/oracle_bench_*` and may be removed by reboot.
These are short-prefix measurements, not a long-run performance guarantee or
new audited gameplay progress. The billion-digit input was installed afterward;
the benchmark did not measure its startup or two-process memory cost.

See [current project state](https://github.com/charliekempf/piPokemonRed/blob/main/docs/current_state.md) for gameplay audits and
[reviewer operations](https://github.com/charliekempf/piPokemonRed/blob/main/docs/reviewer.md) for archive/review behavior.
