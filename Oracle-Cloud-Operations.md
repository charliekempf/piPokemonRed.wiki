# Beginner's Guide to Running piPokemon on Oracle Always Free

This walkthrough takes you from a Windows computer and a new Oracle account to a Linux server running piPokemon. You do not need a previous project checkout or saved run. You will create one VM, install the project, supply your ROM, download pi, and run a small experiment before continuing in the background.

**Instructions checked: September 5, 2026.** Oracle Console labels and offers can change. The [repository operations guide](https://github.com/charliekempf/piPokemonRed/blob/main/docs/oracle_cloud.md) documents the implementation; the historical server snapshot at the end is an example, not a server or credentials shared with readers.

## 1. Understand the experiment and prepare Windows

- **PyBoy** emulates a Game Boy running Pokémon Red. This project converts a fixed stream of pi digits into button presses. Game state never chooses those inputs.
- **Headless** means the simulation runs without a visible game window. It still produces authoritative emulator states.
- **SSH** is the encrypted terminal connection from Windows to your server. An SSH key pair has a public half that goes on the server and a private half that stays on your computer.
- **Checkpoints** save emulator state so interrupted work can resume. Progress files and charts can be newer than the last recoverable checkpoint.

You need Windows PowerShell, an internet connection, an Oracle account, and a legally obtained Pokémon Red ROM. ROMs are not included in the repository. Python and Git will be installed on the server; you do not need them installed locally for this tutorial.

**Windows PowerShell** - open PowerShell from Start and check the SSH client:

```powershell
Get-Command ssh, scp
```

Both commands should be found. If not, open Windows **Settings > Optional features**, add **OpenSSH Client**, then reopen PowerShell. Menu locations vary by Windows version; search Settings for "Optional features." Do not install OpenSSH Server for this workflow.

## 2. Register and understand what stays free

1. Start at [Oracle Cloud signup](https://signup.oraclecloud.com/). Use accurate contact and billing information and complete the verification steps shown. A payment card may be required for identity verification; consult Oracle's [signup instructions](https://docs.oracle.com/en-us/iaas/Content/GSG/Tasks/signingup_topic-Sign_Up_for_Free_Oracle_Cloud_Promotion.htm) for accepted cards and authorization details.
2. Choose your **home region** carefully: this is where your free VM will live, and the home-region choice cannot subsequently be changed. Choose a suitable nearby supported region; availability is not guaranteed. See Oracle's [Free Tier introduction](https://blogs.oracle.com/apex/getting-started-with-oracle-cloud-free-tier-always-free-services-including-oracle-autonomous-database).
3. Sign in to [Oracle Cloud Console](https://cloud.oracle.com/). A **tenancy** is your account's resource container; a **compartment** groups resources within it.
4. Distinguish **Free Trial credits**, which expire, from **Always Free** allowances. A resource covered by trial credits is not necessarily free afterward. This tutorial does not require upgrading to a paid account. Check the account's current eligibility before creating resources. [Oracle Free Tier](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm)

As checked on the date above, Oracle lists 1,500 A1 OCPU-hours and 9,000 GB-hours monthly, equivalent to 2 OCPUs and 12 GB, and 200 GB combined boot/block storage. These allowances are shared across your tenancy. Create the VM and storage in the home region. Idle instances can be reclaimed; free capacity is not an uptime guarantee. The proposed 150 GB boot disk assumes you have no other volumes consuming the allowance. [Always Free resources and reclamation rules](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)

## 3. Create the Ubuntu instance

In the Console, select your home region at the top, then open **Compute > Instances > Create instance**. Use a compartment you control; an otherwise empty account can use its root compartment. Give the instance a recognizable name such as `pipokemon-headless`.

### Image, shape and disk

| Setting | Select |
| --- | --- |
| Image | Canonical Ubuntu 24.04 LTS, ARM64/aarch64 platform image |
| Shape | `VM.Standard.A1.Flex` (Ampere Arm) |
| OCPUs | 2 |
| Memory | 12 GB |
| Boot volume | Custom size: 150 GB; retain default performance settings |
| Extra disks and paid add-ons | None needed |

Choose **Change image** and **Change shape** as needed; pick the Ampere family, not an x86 shape. Use a standard eligible platform image rather than a Marketplace image with license charges. These defaults match the tested environment. See Oracle's [instance creation reference](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/launchinginstance.htm).

### Network and SSH access

A **VCN** is the server's cloud network. A **subnet** is an address range inside it. A public subnet permits public addressing; the VM still needs a public IP, routing and a firewall rule to be reachable.

1. In networking, select **Create new virtual cloud network** and **Create new public subnet** if offered. Otherwise create a VCN and public subnet under **Networking > Virtual cloud networks**, then return and select them. For a new standalone network, use `10.0.0.0/16` for the VCN and `10.0.0.0/24` for its public subnet.
2. Enable **Assign a public IPv4 address** on the primary VNIC (virtual network card).
3. Check that the VCN has an enabled **Internet Gateway**. In the subnet's route table, add or verify destination `0.0.0.0/0` with that gateway as target. An Internet Gateway provides this path; a NAT gateway is not needed for this public-subnet setup. [Oracle Internet Gateway](https://docs.oracle.com/en-us/iaas/Content/Network/Tasks/managingIGs.htm)
4. In the subnet's security list, allow **stateful ingress**, TCP, destination port **22**, source **your Windows connection's public IPv4 address `/32`**. Leave source ports as all. Use the public address shown by your router or a public-IP lookup, not an address beginning `192.168` or `10`. Retain outbound access for package and data downloads.
5. If a default SSH rule already allows `0.0.0.0/0`, narrow that rule instead of merely adding another restricted rule. Rules are additive. If using a network security group too, check it does not retain a broader SSH allowance. Do not expose port 8765; the reviewer will use a tunnel.

### Save your keys and finish creation

In **Add SSH keys**, choose **Generate a key pair for me** and download both the private and public key before continuing. Store them in a private local folder you can find later. Use the private key for `ssh`; the `.pub` file is the public key, not a login credential. Do not upload the private key to GitHub or paste it into the Console. If using an existing pair, upload only its public key.

Before pressing **Create**, verify the home region, image, A1 shape, CPU/RAM totals and storage totals against your current free allowances. Check any pricing estimate and eligibility notices: a trial credit balance alone is not proof of ongoing free usage. If the choices exceed the allowance or show unexplained paid resources, stop and correct them. Do not accept a paid shape substitution to get past a capacity error.

Wait for **Running**, then record the instance's **public IP address**. If capacity is unavailable, try another availability domain within the same home region or retry later; creation is not guaranteed. [Oracle capacity guidance](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)

### If you forgot to assign a public IP

Open the instance's **Networking / Attached VNICs**, select its primary VNIC, then open **IP administration / IPv4 addresses**. Edit the primary private IP and assign an **ephemeral public IP**. The VNIC must be in a public subnet; a private subnet cannot be fixed merely by assigning an address. Verify its gateway and route as above. Console section names can vary; see Oracle's [assigning a public IP to an existing instance](https://docs.oracle.com/iaas/Content/Network/Tasks/assigning-ephemeral-public-existing-private-ip.htm).

## 4. Connect from Windows

Replace each placeholder, retaining quotes. Keep this PowerShell window open; subsequent uploads and tunnels use the same variables.

**Windows PowerShell:**

```powershell
$OCI_HOST = '<your-instance-public-ip>'
$OCI_KEY = '<absolute-path-to-your-private-key>'
Test-Path -LiteralPath $OCI_KEY
ssh -i $OCI_KEY "ubuntu@$OCI_HOST"
```

`Test-Path` should return `True`. Confirm that the destination is the instance you just created when SSH asks about a first connection's host key. The Ubuntu login user is **`ubuntu`**, not `root` or `opc`. A successful connection displays a Linux shell prompt. [Oracle SSH instructions](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/connect-to-linux-instance.htm)

From here, commands labeled **Server terminal** run inside that SSH session. For commands labeled **Windows PowerShell**, open a second PowerShell window and define the variables there too, or type `exit` to leave SSH first. Do not paste PowerShell variables into the Linux shell.

## 5. Install the project on the server

**Server terminal:**

```bash
uname -m
sudo apt-get update
sudo apt-get install -y git curl python3-venv python3-dev python3-tk build-essential
git clone https://github.com/charliekempf/piPokemonRed.git /home/ubuntu/piPokemonRed
cd /home/ubuntu/piPokemonRed
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip install pytest
.venv/bin/python scripts/manage_project_docs.py --check
```

`uname -m` should show `aarch64`. The environment pins PyBoy to the project's supported version. `python3-tk` is necessary because shared analysis imports Tkinter even during headless recording. Stop and resolve failed commands before continuing. These clone instructions assume the destination does not exist; for an existing checkout use the update section below.

All later server project commands start in `/home/ubuntu/piPokemonRed`. Using `.venv/bin/python` avoids depending on shell activation.

## 6. Supply the ROM and pi digits

### Upload your legally obtained ROM

You need only the ROM on Windows; no local project clone is required. The upload sets the filename expected by the program.

**Windows PowerShell:**

```powershell
$ROM_PATH = '<absolute-path-to-your-Pokemon-Red-ROM.gb>'
scp -i $OCI_KEY $ROM_PATH "ubuntu@${OCI_HOST}:/home/ubuntu/piPokemonRed/roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb"
```

**Server terminal:**

```bash
cd /home/ubuntu/piPokemonRed
sha256sum 'roms/Pokemon - Red Version (USA, Europe) (SGB Enhanced).gb'
```

The reference USA/Europe ROM is 1,048,576 bytes with SHA-256 `5ca7ba01642a3b27b0cc0b5349b52792795b62d3ed977e98a09390659af96b7b`. A different hash needs investigation before assuming compatibility with these reference results. Do not download a ROM from an unverified source to make it match.

### Download one billion digits directly to the VM

The [MIT SIPB file](https://stuff.mit.edu/afs/sipb/contrib/pi/pi-billion.txt) contains `3.` followed by one billion decimal places. The project convention is one billion digit characters including the leading `3`. The procedure streams the conversion, verifies the reference hash, then installs it. It uses about 2 GB of temporary disk space. Run it once; an existing target is deliberately protected.

**Server terminal** - copy the whole block, including the final `PY`:

```bash
cd /home/ubuntu/piPokemonRed
if [ ! -e data/pi_1b_digits.txt ]; then
  curl --fail --location --retry 5 --continue-at - \
    --output data/pi-billion.source.tmp \
    https://stuff.mit.edu/afs/sipb/contrib/pi/pi-billion.txt
fi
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

Expected installed file: `data/pi_1b_digits.txt`, exactly **1,000,000,000 bytes**, SHA-256 `edc4e3ad311ff0db8188512f53bc7d382c7ed0256a9d0686ac156af3ea8725f6`. An interrupted download can be resumed by rerunning the block; if the destination already exists, verify it instead of overwriting it.

**Server terminal:**

```bash
sha256sum data/pi_1b_digits.txt
stat -c '%n %s bytes' data/pi_1b_digits.txt
git check-ignore data/pi_1b_digits.txt roms/*.gb
```

Both inputs are ignored by Git. A run manifest binds the entire file hash: replacing the digit file with a longer file later is not a compatible resume, even if its prefix matches.

## 7. Build chart data from source

The progression graph turns observed positions into objective distances. Build it on this VM, without copying caches from someone else's machine. The disassembly supplies analysis data; PyBoy and your ROM still run the game.

**Server terminal:**

```bash
cd /home/ubuntu/piPokemonRed
git clone https://github.com/pret/pokered.git tools/pokered
.venv/bin/python scripts/build_progression_world.py
.venv/bin/python scripts/precompute_progression_distances.py
ls -lh results/progression_world.json results/progression_distance_cache.json
```

Wait for both builders to finish successfully. They create ignored local assets under `results/`. If `tools/pokered` already exists, inspect that checkout rather than cloning over it. See [Measuring Game Progress](Measuring-Game-Progress) for interpretation and the [progression implementation guide](https://github.com/charliekempf/piPokemonRed/blob/main/docs/progression_gates.md) for provenance and limitations.

## 8. Run a small first experiment

This tutorial assumes there is no existing `super_stride` run. Leave progression recording enabled so the first run creates chart samples.

**Server terminal:**

```bash
cd /home/ubuntu/piPokemonRed
.venv/bin/python -u scripts/run_pi_pyboy.py \
  --config config/super_stride.json --digits data/pi_1b_digits.txt \
  --max-digits 10000 --checkpoint-digits 1000
```

It should say it is starting from reset, print checkpoint progress and return to the prompt after 10,000 digits. Loading the billion-digit file and initializing analysis take time. The runner keeps `sound_emulated=True` while suppressing audio output; never disable the APU or change timing to speed up this tutorial.

**Server terminal** - inspect success:

```bash
.venv/bin/python -m json.tool runs/super_stride/progress.json
ls runs/super_stride/checkpoints/
ls -lh runs/super_stride/progression_distance_v2.h5
```

Look for `digits_consumed: 10000`, a `checkpoint_10000_digits.state` file, and a nonempty HDF5 archive. The folder also contains `input_config.json`, `run_manifest.json` and screenshots. "Already complete" means existing checkpoints reached the target; it is not a reason to use destructive `--fresh`.

## 9. Continue charting after disconnecting

First check for an existing runner. If one is already writing this run, do not launch another.

**Server terminal:**

```bash
pgrep -af '[r]un_pi_pyboy.py'
```

If no writer exists, resume the same run. Omitting `--max-digits` uses the full digit file. This example saves every 10,000 digits to reduce the work lost on interruption; the initial tutorial used a shorter interval.

**Server terminal:**

```bash
mkdir -p logs
nohup .venv/bin/python -u scripts/run_pi_pyboy.py \
  --config config/super_stride.json --digits data/pi_1b_digits.txt \
  --checkpoint-digits 10000 >> logs/super_stride.log 2>&1 < /dev/null &
```

`nohup` lets the process survive SSH logout. It does not install a service or restart the process after a reboot, crash, or cloud reclamation. Confirm it resumed before disconnecting.

**Server terminal:**

```bash
tail -n 30 logs/super_stride.log
pgrep -af '[r]un_pi_pyboy.py'
.venv/bin/python -m json.tool runs/super_stride/progress.json
```

`progress.json` is replaced after completed chunks of at most 10,000 digits, bounded by the checkpoint interval. It reports consumed digits, elapsed time, digits/second, FPS and `last_state`. It may not exist during startup and remains after exit. At the historical approximately 117 digits/s, a 10,000-digit update takes roughly 85 seconds; this is illustrative, not a performance promise. Logs print checkpoints, and `-u` prevents output buffering.

### Stop and resume

For a foreground process use Ctrl+C. For a background process, obtain its PID using the listing above, verify its command line identifies this headless runner and run, then use `kill -TERM` with that numeric PID. Never stop unrelated Python processes or the reviewer. Prefer stopping immediately after a checkpoint completes.

Termination does not create a final checkpoint. SIGTERM also does not perform a graceful HDF5 close; interrupted writes may require archive recovery before resuming analysis. Resume loads the last completed savestate, which can lag the progress JSON or archive. If an interrupted archive fails to reopen, preserve it and diagnose/rebuild analysis from canonical checkpoints using the linked [running guide](Running-and-Resuming-Experiments); do not bypass manifests or delete the run. Restart with the same compatible inputs and settings.

## 10. Optional: inspect the reviewer through an SSH tunnel

Run the reviewer as a separate process; it can read while headless charting continues. In another SSH session, keep it bound to loopback:

**Server terminal:**

```bash
cd /home/ubuntu/piPokemonRed
.venv/bin/python scripts/review_web.py \
  --config config/super_stride.json --digits data/pi_1b_digits.txt \
  --checkpoint latest --host 127.0.0.1 --port 8765
```

Keep that terminal open. From another Windows PowerShell window, define `OCI_HOST` and `OCI_KEY` again and open the tunnel:

**Windows PowerShell:**

```powershell
ssh -N -L 8765:127.0.0.1:8765 -i $OCI_KEY "ubuntu@$OCI_HOST"
```

This window normally stays blank while the tunnel is active. Open [http://127.0.0.1:8765](http://127.0.0.1:8765) in your local browser. In Codex, use the in-app browser. No public reviewer port is needed. If local port 8765 is busy, use `-L 8766:127.0.0.1:8765` and browse local port 8766 instead. Keep both the tunnel and reviewer sessions open; Ctrl+C closes each foreground process. See [Using the Web Reviewer](Using-the-Web-Reviewer).

## 11. Maintenance, backups and multiple runners

**Server terminal** - monitor capacity:

```bash
cd /home/ubuntu/piPokemonRed
df -h .
free -h
du -sh runs/*
```

The full digit text uses roughly 1 GB per process before other memory needs. Checkpoints, screenshots and per-input HDF5 samples keep growing; free compute does not imply unlimited disk. Back up before the disk fills or you terminate a VM. Deleting a boot volume destroys its data.

For a coherent backup, stop writers as described above and check that the run's files are readable. Copy the **whole run folder**, including the manifest and copied config, and preserve its exact ROM/digit inputs separately. A live file copy is not a guaranteed consistent HDF5 backup.

**Windows PowerShell** - with SSH variables set, save to a new local backup folder:

```powershell
$BACKUP_DIR = Join-Path $env:USERPROFILE ('Documents\piPokemon-backup-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
New-Item -ItemType Directory -Path $BACKUP_DIR
scp -r -i $OCI_KEY "ubuntu@${OCI_HOST}:/home/ubuntu/piPokemonRed/runs/super_stride" $BACKUP_DIR
```

Verify the transfer completed, retain the exact input hashes and repository revision, and resume charting when ready. Never add backups, ROMs or keys to GitHub.

For a source update, stop the runner/reviewer first, preserve checkpoints, and inspect local changes. Only pull into a clean checkout; do not discard changes to force an update.

**Server terminal:**

```bash
cd /home/ubuntu/piPokemonRed
git status --short
git pull --ff-only
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python scripts/manage_project_docs.py --check
```

Read release changes before resuming: an emulator or semantics update can invalidate a manifest. Maintain a compatible environment for old runs. Changing the checkpoint interval does not authorize changing input timing, ROM, digit hashes or emulator settings.

**Parallel runs:** every process needs its own resolved run directory, manifest, checkpoints and HDF5 archive. The config's display name determines the directory; `--run-name` alone does not isolate identical configs. On a fresh checkout, Super Stride and the tracked Simple Stride config resolve to distinct folders, but they are different trajectories. Two identical runs duplicate deterministic work; use separate checkouts if deliberate replication is needed. The initial workflow uses one runner. See [Running and Resuming Experiments](Running-and-Resuming-Experiments).

## 12. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Signup or verification fails | Confirm your supplied details and card eligibility against Oracle's signup help; contact Oracle support for account-specific rejection. |
| A1 shape missing or out of capacity | Verify home region and Ampere shape selection; try another supported availability domain or later. Do not substitute a paid shape. |
| Image incompatible or wrong architecture | Confirm Ubuntu ARM64 and `VM.Standard.A1.Flex`; `uname -m` should report `aarch64`. |
| No public IP | Follow the primary-VNIC assignment steps above; verify a public subnet. |
| SSH timeout | Check Running state, current public IP, gateway, subnet route, TCP 22 ingress and your current client public IP. A changed home/VPN address requires updating the `/32` rule. |
| `Permission denied (publickey)` | Use `ubuntu`, the matching private key, and the instance created with its public key. A `.pub` file cannot authenticate. |
| Private-key permissions too open | In Windows file Properties > Security > Advanced, restrict the private key to your user as appropriate and remove broad inherited access; retry SSH. Do not make the key publicly readable. |
| Missing Tkinter or Python package | Install `python3-tk` and run through `.venv/bin/python`; reinstall the tracked requirements in that environment. |
| Missing ROM/digits/world | Check the exact paths, run from the repository root, verify hashes, and complete the two analysis-build commands. |
| Manifest mismatch | Restore the original inputs/settings and matching environment. Do not use `--fresh` or legacy adoption as an error workaround. |
| No progress update | Check process and log state; initial input loading and completed-chunk intervals take time. The JSON alone does not prove a process is alive. |
| Disk full or process disappeared | Check disk, memory, logs and Oracle instance state; preserve the run before recovery. Restart only after resolving the cause. |
| Reviewer cannot connect | Keep reviewer and SSH tunnel running, use the matching local tunnel port, and check for a local port conflict. |

Before trial expiry, confirm that all resources fit the current Always Free entitlement. Retain off-server backups and monitor notices; an idle VM can be reclaimed. Do not generate artificial load to avoid reclamation. Consult Oracle's [trial lifecycle](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm) and [idle-instance criteria](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm).

## Appendix: historical deployment and benchmark

The following describes the project's existing VM at its audit date, not what you should expect to find in your new account. No public address or private key is published.

### Audited deployment: 2026-09-05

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



### Audited one-versus-two-runner benchmark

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
