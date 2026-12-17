# VLM negative-transfer research — complete restart handover

**Latest snapshot:** 12 December 2026, 00:15 Bangladesh time (Asia/Dhaka).  
**Current milestone:** Dataset preparation and local transfer inventory complete. Hugging Face upload started but completion unconfirmed; the user is considering direct transfer to Vast.ai with WinSCP.  
**Purpose:** Upload this single Markdown document to a new ChatGPT conversation to restore the working context, commands, evidence, decisions and available script source without restarting dataset preparation.

## 0. Read first: instructions for the next assistant

- Read this current update first. The full previous 11 December handover and its original 7 December historical appendix follow below, preserved verbatim. **This current update overrides earlier milestone statements and obsolete commands.** Do not interpret older instructions to use `training/` or to create another bucket as current instructions.
- User works in Windows VS Code, Git Bash MINGW64, project `D:/dataset preparation` (Git Bash `/d/dataset preparation`), existing `.venv` on Windows. User prefers English, straightforward one-step-at-a-time technical instructions, exact copyable commands, and checking actual terminal output before moving ahead. WSL installation is not confirmed and is unnecessary for WinSCP.
- Do not restart dataset collection, recreate the already prepared HPatches V2, delete V1, or assume any transfer/experiment has finished. No actual model training or baseline evaluation is confirmed in this workflow.
- Use the active `training_v2/` dataset manifests and the verified `transfer_files_v2.txt` inventory. Do not use the earlier V1 export. Do not require the user to repeat the project details already in this file.
- The last user question before this handover was how to use WinSCP from scratch to transfer the dataset directly to a Vast.ai GPU. The assistant provided the setup guide; the user has **not confirmed completing any of the WinSCP checklist steps**. Next action: guide the user through local setup, starting with WinSCP installation or archive preparation depending on their actual progress. Do not rent a GPU prematurely. Do not assume the user has stopped the Hugging Face upload.
- Distinguish local script-reported verification, user-reported work, proposals, and unverified external claims. The raw dataset files, actual local runtime and remote GPU storage are not embedded here. Do not claim exact paper reproduction or guaranteed negative transfer.

## 1. Current project at a glance

Thesis: prediction and mitigation of negative transfer during vision-language model fine-tuning (CSE/EEE499). Reference paper: Sachdeva et al., *Understanding Task Transfer in Vision-Language Models*, CVPR 2026, arXiv:2511.18787v2 (9 April 2026), https://arxiv.org/abs/2511.18787. Relevant pages of uploaded PDF: Section 4 (PDF p.5), Figure A.11 (p.12), Appendix A.5–A.6 (p.15), Table A.4 (p.21).

| Item | Active configuration/status |
|---|---|
| Model | Proposed Qwen/Qwen2.5-VL-3B-Instruct; revision not pinned |
| Source training tasks | Spatial Relation (VSR), Visual Similarity (DreamSim NIGHTS), Visual Correspondence (HPatches V2) |
| Training samples | 4,000 each; 12,000 total |
| Evaluation tasks | Six complete BLINK validation configs: VC, SR, VS, RD, AS, FD |
| Evaluation questions | 823 |
| Combined questions | 12,823 |
| Unique training image paths | 23,081 |
| Unique evaluation image paths | 1,895 per transfer inventory |
| Active transfer size | 28.662 decimal GB at last exact console report |
| Local dataset | Preparation, V2 export, transfer inventory passed |
| HPatches V2 | 51 sequences, 255 original pairs, 8,000 annotated PNGs, 4,000 questions |
| HPatches validation | 4,000 geometry records verified, user reported visual review passed; leakage clearance provisional |
| HF bucket | `Bilash911/vlm-exp-dec11`, created by user; partial upload observed |
| WinSCP / TAR / Vast.ai | Proposed alternate transfer; not confirmed started |
| Baseline, model runtime scripts, LoRA, PGF results | Not completed or executed in this workflow |

### Final training dataset statistics

| Task | Examples | Images/example | Unique paths | Storage (GB) | Labels |
|---|---:|---:|---:|---:|---|
| SR | 4,000 | 1 | 3,081 | 0.474 | 2,000 A / 2,000 B |
| VS | 4,000 | 3 | 12,000 | 12.298 | 2,000 A / 2,000 B |
| VC V2 | 4,000 | 2 | 8,000 | 13.610 | 1,000 each A/B/C/D |
| Total | 12,000 | — | 23,081 | 26.383 | — |

Rounded individual storage sizes may sum differently from aggregate. Evaluation folder historical size 2.271 GB. The inventory includes selected provenance JSONs as well as image files and nine manifests. Full preparation methods, validation records, older V1 statistics and exact Python scripts are below.

### Scientific decisions still pending

Original proposal: LoRA r=8, alpha=16, LR=1e-4, weight decay 0, warmup ratio 0.03, cosine schedule, effective batch 16, three epochs (about 750 updates), seeds 42/123/3407. Later recommendation: equal-budget 2,500 optimizer steps (10 epochs on 4,000 examples at effective batch 16), four seeds, intermediate checkpoints and independent source-task development sets. **This was a recommendation, not an approved final change.** Paper has task-specific durations (VSR 7k/5 epochs, NIGHTS 15,914/2,500 steps, HPatches 6k/10 epochs), four seeds and GPT-4.1 response extraction with official BLINK evaluation. Document methodological deviations and possible overfitting; no training schedule guarantees negative transfer.

## 2. Local transfer inventory — confirmed milestone

The user ran `python scripts/create_transfer_list_v2.py` successfully after the 11 December handover. Exact console output:

```text
Optional provenance report not found: reports/blink_vc_coordinate_audit.json
{
  "manifests": 9,
  "training_samples": 12000,
  "evaluation_samples": 823,
  "unique_training_images": 23081,
  "unique_evaluation_images": 1895,
  "total_files": 24995,
  "total_bytes": 28661986308,
  "total_gb": 28.662
}
TRANSFER INVENTORY PASSED. No data copied or uploaded.
```

This is the last exact inventory output shown in text. Missing audit JSON was optional, not a failure. Assistant supplied the original `blink_vc_coordinate_audit.json` and instructed the user to place it in `reports/` and rerun inventory; user replied `done`. Expected count if added is 24,996 and expected bytes if no other changes is 28,662,009,226 if the exact attached 22,918-byte report was added and nothing else changed (conditional calculation, not a confirmed inventory; obtain the exact new report). Subsequent upload screenshots were described as showing 24,995 files, so whether the audit JSON was actually included remains unconfirmed. Recheck inventory locally before packaging; don't force an expected count or invent an error if only optional provenance differs.

Actual script behavior (see exact source in prior handover): reads three training manifests and six evaluation manifests; validates evaluation SHA-256, counts, relative paths and file existence; deduplicates paths and includes available selected JSON provenance reports. It creates `transfer_files_v2.txt` and `reports/transfer_v2_report.json`. It does **not** include those two generated files themselves in the transfer list, nor trainer/evaluator runtime scripts or the raw geometry metadata by default. Preserve those separately for reproducibility. Does not checksum each image or re-decode it.

### Exact active paths

```text
D:/dataset preparation/
  training_v2/
    spatial_relation.jsonl
    visual_similarity.jsonl
    visual_correspondence.jsonl
  evaluation/
    Spatial_Relation/{data.jsonl,images/}
    Visual_Similarity/{data.jsonl,images/}
    Visual_Correspondence/{data.jsonl,images/}
    Relative_Depth/{data.jsonl,images/}
    Art_Style/{data.jsonl,images/}
    Forensic_Detection/{data.jsonl,images/}
  raw/vsr/images/                # referenced only
  raw/nights/ref/                # referenced only
  raw/nights/distort/            # referenced only
  prepared/hpatches_v2/images/   # 8,000 active annotated PNGs
  reports/                       # selected JSON reports
  scripts/create_transfer_list_v2.py
  scripts/upload_vlm_v2_fixed.py
  transfer_files_v2.txt
  reports/transfer_v2_report.json
```

Never upload the entire project indiscriminately: exclude `.venv`, HF cache, `training/` V1, `prepared/vc_images/` V1, raw HPatches PPMs/archives/homographies, unreferenced NIGHTS/VSR images and HTML previews from the runtime transfer. Keep original data, source metadata, preprocessing scripts and reports locally for audit/reproducibility. Model weights can be downloaded directly on the rented instance. Training/evaluation runtime code is not yet ready and must be created separately.

## 3. Hugging Face bucket upload history (partial, not verified complete)

User created bucket `Bilash911/vlm-exp-dec11`, not the initially suggested `vlm-negative-transfer-v2`. URL: https://huggingface.co/buckets/Bilash911/vlm-exp-dec11 . New bucket was shown in user screenshot; script subsequently connected. No access token or private key is included here.

Original `upload_vlm_v2.py` rejected the actual bucket name because of its hardcoded validation. Assistant supplied `upload_vlm_v2_fixed.py` hardcoded to the actual bucket ID. Exact scripts are embedded in Appendix C of this update. Fixed script uses `huggingface_hub.batch_bucket_files`, `list_bucket_tree`, `list_buckets`, checks private bucket, compares inventory count/size to local report, refuses unexpected remote files, skips existing path+size matches, uploads pending files in sequential batches of 128, and writes `reports/upload_v2_report.json` after final verification. Remote verification is path and size only, not cryptographic equivalence. The local user may have edited batch size; this is not confirmed. Do not assume the attached copy equals the current local version.

### Chronological speed troubleshooting

| Observation | Recorded detail |
|---|---|
| Initial upload | About 1,792/24,995 processed; Xet new data rate about 170 KB/s (2.72 MB/s processing rate is not actual upload rate) |
| Enabled high-performance mode | At restart 2,048 files matched by size, 22,947 pending; momentary rate about 1.34 MB/s |
| Later rate | 2,304/24,995 files processed excluding active batch; rates about 723 KB/s and 294 KB/s in separate batches |
| User reported Wi-Fi checked | Assistant suggested increasing outer batch size 128→512 and setting fixed upload concurrency 16; user reported it became slower |
| Restore adaptive | `unset HF_XET_FIXED_UPLOAD_CONCURRENCY`; user said rate improved; screenshot at restart showed 2,944 matched / 22,051 pending |
| Further tuning | `HF_XET_CLIENT_AC_INITIAL_UPLOAD_CONCURRENCY=32` suggested experimentally; sustained improvement not confirmed |
| PC restarted | Assistant provided resume commands; user did not supply new completion report |
| Alternate transfer request | User asked about Direct SSH + TAR + rsync and then WinSCP; no final HF upload result received |

Rates above are momentary screenshot readings described in chat, not a measured end-to-end average. File-count progress is not byte progress. HF Xet deduplication, server overhead, local disk and routing can affect speed. Fixed concurrency made the user's experience worse, so do not reapply it by default. Environment variables reset in a fresh Git Bash session unless persisted elsewhere. High-performance mode may increase CPU and RAM usage; verify current installed version and official documentation if troubleshooting again (https://huggingface.co/docs/huggingface_hub/en/package_reference/environment_variables).

### Resume HF if the user chooses that route

```bash
cd '/d/dataset preparation'
source .venv/Scripts/activate
unset HF_HUB_DISABLE_XET
unset HF_XET_FIXED_UPLOAD_CONCURRENCY
export HF_XET_HIGH_PERFORMANCE=1
# Optional experimental setting used previously; remove if speed worsens:
export HF_XET_CLIENT_AC_INITIAL_UPLOAD_CONCURRENCY=32
python scripts/upload_vlm_v2_fixed.py Bilash911/vlm-exp-dec11
```

`unset HF_XET_CLIENT_AC_INITIAL_UPLOAD_CONCURRENCY` restores default initial adaptive setting. No need to create a new bucket or re-upload completed matching files. Ctrl+C stops the local upload; completed remote files are retained. Interrupted current batch may need retry. Final `upload_v2_report.json` is pending. Do not run HF upload and direct transfer simultaneously; they compete for bandwidth. Preserve existing partial bucket rather than delete it. A dedicated cloud copy may be convenient for later GPU instances.

## 4. Evaluation scope discussion — expansion proposed, NOT adopted

User asked why BLINK evaluation has 823 questions. Current six configs are complete validation splits according to the local export and the inventory, not a deliberate sample reduction within each task. Paper Section 4 uses 13 tasks, omits IQ Test because no corresponding training set, and uses validation split. In the prior chat the assistant reported BLINK validation total 1,901, IQ Test 150, inferred paper total 1,751; this was a calculation from reported public benchmark counts, not a total explicitly stated by the paper. The per-task counts below were stated in the previous answer and sum correctly, but the local `evaluation_export_report.json` has not been attached for independent confirmation. Verify counts from actual pinned benchmark data before designing or reporting an expanded experiment, rather than treating the earlier answer as authoritative.

| Task | Previously stated validation count | Current evaluation? |
|---|---:|---|
| Visual Correspondence | 172 | Yes |
| Spatial Relation | 143 | Yes |
| Visual Similarity | 135 | Yes |
| Relative Depth | 124 | Yes |
| Art Style | 117 | Yes |
| Forensic Detection | 132 | Yes |
| Counting | 120 | No |
| Jigsaw | 150 | No |
| Functional Correspondence | 130 | No |
| Semantic Correspondence | 139 | No |
| Object Localization | 122 | No |
| Multi-view Reasoning | 133 | No |
| Relative Reflectance | 134 | No |
| IQ Test | 150 | No; paper also excludes |

The assistant proposed expanding to all 13 paper tasks while retaining 3 source training tasks. Based on the reported counts, evaluation would grow 823→1,751 (+928, ~2.13x inference workload), matrix 3x6→3x13 (18→39 cells, 15→36 off-diagonal relationships). No extra training runs purely from adding evaluation columns. **The user has not agreed to this expansion and it has not been implemented.** Existing inventory/transfer scripts explicitly require six tasks and 823 questions. If expansion is approved, fetch and verify the remaining configs, re-screen all three training sources against the expanded validation set, handle any new overlaps, revise manifests/reports and inventory, and freeze the evaluation protocol before transfer/experiments. Do not silently change current dataset. Three source tasks, even with 13 targets, still offer limited independent transfer relationships for a generalized predictor.

## 5. Direct SSH + TAR + WinSCP — latest proposed workflow

Goal: send the current verified dataset directly from Windows to Vast.ai, bypass HF upload overhead. WinSCP SFTP is simpler than WSL/rsync for this user. Single uncompressed TAR reduces per-file overhead and can be resumed with SFTP. It is not guaranteed faster; ISP uplink, routing and host limits still matter. GPU is normally billed while active during transfer; temporary double disk use for archive+extraction. Use only one transfer at a time. Do local preparation before rental. No WinSCP/TAR/SSH setup or GPU instance has been confirmed as completed.

### Phase A — Local setup (next action)

1. Install WinSCP from https://winscp.net/eng/download.php (Commander interface). Git Bash suffices for TAR; no WSL needed for WinSCP.
2. Open the current project, verify free disk space and inventory. Need roughly 30–32 GB additional free space on D: for the uncompressed archive; check before writing. If not enough, consider direct rsync using manifest or a staged selected directory (requires storage), not uploading entire raw folders.

```bash
cd '/d/dataset preparation'
source .venv/Scripts/activate
python scripts/create_transfer_list_v2.py
df -h /d
sed 's/\r$//' transfer_files_v2.txt > transfer_files_v2_lf.txt
wc -l transfer_files_v2_lf.txt
```

Create TAR only if it does not already exist or after verifying a previous incomplete archive. **Do not overwrite an existing verified archive during a resumed upload.** Standard GNU tar in Git Bash should accept these options; check `tar --version` if unsupported. If necessary, use WSL GNU tar with `/mnt/d/` paths.

```bash
tar -cf /d/vlm_dataset_v2.tar \
    --no-recursion --verbatim-files-from \
    -T transfer_files_v2_lf.txt
```

No gzip/ZIP needed; JPEG/PNG are already compressed. Expected archive approximately 28.7 GB with TAR headers/padding, not exactly the inventory byte count. Verify file count and list:

```bash
ls -lh /d/vlm_dataset_v2.tar
tar -tf /d/vlm_dataset_v2.tar | wc -l
tar -tf /d/vlm_dataset_v2.tar | LC_ALL=C sort > /d/vlm_dataset_v2_contents.txt
LC_ALL=C sort transfer_files_v2_lf.txt > /d/vlm_dataset_v2_expected.txt
diff /d/vlm_dataset_v2_expected.txt /d/vlm_dataset_v2_contents.txt
sha256sum /d/vlm_dataset_v2.tar
```

No `diff` output means listed paths agree (GNU tar may normalize path names; inspect any differences). Save SHA-256 locally for remote comparison. Archive file is `D:\vlm_dataset_v2.tar`, not the project directory. The inventory and report are intentionally outside the archive; send them as small separate files for later verification if desired. These extra verification commands are recommended improvements, not commands the user has already executed.

### Phase B — SSH key before renting

```bash
ls -la ~/.ssh/
# Only if no suitable key exists:
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
```

Do not overwrite an existing key; use a passphrase. Add only the public `.pub` key to Vast.ai account SSH keys: https://cloud.vast.ai/manage-keys/ (dashboard links can change). Never share private key, passphrase or access token. Existing key may be reused if suitable and authorized. Confirm public key registered before instance creation.

### Phase C — Select instance AFTER local preparation

Suggested, not booked: RTX 4090 (24 GB VRAM) or RTX 5090 (32 GB), system RAM ≥32 GB preferred, PyTorch CUDA image, on-demand, direct SSH, reliable host, reported network download preferably ≥500 Mbps, disk ≥150 GB recommended for archive (29 GB), extraction (29 GB), model, caches, checkpoints and headroom. Exact GPU memory requirements depend on processor token budget, training settings, optimizer and attention implementation; smoke test needed. Check actual available workspace storage and billing. Host speed cannot exceed user's actual uplink. Destroying instance may destroy local dataset; preserve backup. Stopped instances may still incur storage cost; bandwidth charges may apply.

In Vast dashboard select **Direct SSH** connection, not proxy SSH. Example only:

```bash
ssh -p 45678 root@192.0.2.10
```

Use actual username, host and port from dashboard (example IP reserved for documentation). Connect in Git Bash to confirm authentication and host fingerprint, check `df -h /workspace`, `ls -ld /workspace`. `/workspace` is a proposed destination and must be checked against actual instance storage. If different, adapt all subsequent paths. Do not bypass SSH host-key verification.

### Phase D — WinSCP connection and upload

WinSCP New Site settings: file protocol SFTP; hostname = direct SSH host/IP; port = actual direct SSH port; username = actual SSH username (often root); password blank when using key. Advanced → SSH → Authentication → Private key file: choose local OpenSSH private key (e.g. `C:\Users\<Windows username>\.ssh\id_ed25519`), never `.pub`. WinSCP may ask to convert to PuTTY `.ppk`; save locally. Save session, login, verify host fingerprint.

Options → Preferences → Transfer → Endurance: enable automatic reconnect and transfer resume for all files; set transfer mode Binary and speed limit Unlimited in the relevant transfer settings. Menu names may vary with WinSCP version. Default SFTP temporary filename/resume feature often uses `.filepart`; retain it if disconnected. Reconnect to same host/destination and retry same unchanged archive to resume. Do not recreate TAR or overwrite a partial transfer unless intentionally starting over. No WinSCP upload confirmation yet.

Commander left panel `D:\`; right panel actual remote workspace, normally `/workspace/`. Drag `vlm_dataset_v2.tar` from local to remote. If possible also send `transfer_files_v2.txt` and `reports/transfer_v2_report.json` separately into workspace for verification, not an entire reports directory. Monitor actual transfer rate, PC sleep settings and rental cost. Stop HF upload first. No runtime scripts are included in TAR unless explicitly added; download weights on server.

### Phase E — Verify and extract on remote (not yet executed)

From local Git Bash compute local SHA-256 (if not already done):

```bash
sha256sum /d/vlm_dataset_v2.tar
```

Connect to instance using its actual SSH command. Remote commands (assuming `/workspace` verified):

```bash
sha256sum /workspace/vlm_dataset_v2.tar
# Confirm identical local and remote SHA-256 before extraction.
df -h /workspace
mkdir -p /workspace/vlm_project
tar -xf /workspace/vlm_dataset_v2.tar -C /workspace/vlm_project
cd /workspace/vlm_project
ls training_v2/
ls evaluation/
ls reports/
du -sh .
find . -type f | wc -l
```

Compare file count and paths against local inventory (excluding any extra files subsequently added). Check all nine manifests and their referenced images exist; rerun equivalent count/path checks on Linux, without assuming Windows venv can be reused. Optional `transfer_files_v2.txt` and transfer report can be placed at expected paths for verification; `create_transfer_list_v2.py` can be transferred separately if needed. If archive hash mismatches, do not extract; investigate or retransfer. Only remove remote TAR once extraction and verification pass and backup is secure. Do not delete local originals/V1.

### Transfer estimates (ideal, not promised)

| Actual sustained upload | Ideal 28.662 GB time |
|---:|---:|
| 0.5 MB/s | 15 h 55 m |
| 1 MB/s | 7 h 58 m |
| 2 MB/s | 3 h 59 m |
| 5 MB/s | 1 h 36 m |
| 10 MB/s | 48 m |
| 20 MB/s | 24 m |

Decimal units; overhead, TAR padding, hashing, extraction and retries excluded. Rental cost = actual hours × hourly GPU rate plus storage/network charges. Earlier example $0.35/h is illustrative, not a booked rate. At 5 MB/s, ideal GPU transfer cost ~ $0.56 before additional costs. Check actual bandwidth by real upload rate; Wi-Fi link speed or advertised download speed is not WAN upload throughput.

## 6. Alternative direct SSH + rsync (if preferred instead of WinSCP)

Not executed. WSL Ubuntu is the recommended rsync environment for Windows; if already installed, skip installation. PowerShell (administrator):

```powershell
wsl --install -d Ubuntu
```

Restart if required; open Ubuntu, then:

```bash
sudo apt update
sudo apt install -y rsync openssh-client tar
cd '/mnt/d/dataset preparation'
rsync --version
```

Windows and WSL SSH directories may differ. Use/register the public key from the environment that will connect; never overwrite private keys. The same TAR on D: is accessible at `/mnt/d/vlm_dataset_v2.tar`. Verify storage and prepare it first if not already made. On remote instance install `rsync` if absent (use appropriate package manager and permissions); verify `/workspace` path. From local Ubuntu, replacing actual host/port/user:

```bash
rsync -ah --partial --append-verify --info=progress2 \
    -e "ssh -p YOUR_PORT -o ServerAliveInterval=30 -o ServerAliveCountMax=6" \
    /mnt/d/vlm_dataset_v2.tar \
    root@YOUR_IP:/workspace/
```

Rerun same command after interruption for partial archive resumption. Keep archive unchanged; verify SHA-256 at end. Alternative without extra local 29 GB TAR disk requirement: rsync exact inventory directly; more per-file overhead, but avoids duplicate storage. Run from WSL project root; destination must exist and use actual host/port/user:

```bash
cd '/mnt/d/dataset preparation'
sed 's/\r$//' transfer_files_v2.txt > transfer_files_v2_lf.txt
rsync -rth --partial --info=progress2 \
    --files-from=transfer_files_v2_lf.txt \
    -e "ssh -p YOUR_PORT" \
    ./ root@YOUR_IP:/workspace/vlm_project/
```

This uses size/time checks by default for existing files; for a strong audit use checksums/manifest verification separately. Do not upload both archive and individual files unless intentionally needed. Do not run multiple transfers concurrently. WinSCP remains the latest requested approach, not rsync.

## 7. Resume checklist and future experiment sequence

| Stage | Latest status |
|---|---|
| Dataset selection, preparation, leakage screen and V2 corrections | Complete, with limitations documented |
| Training V2 and six-task evaluation export | Complete |
| Transfer inventory | Passed, optional audit inclusion not reverified |
| HF private bucket creation | Complete, partial upload observed |
| HF completion verification | Pending; may switch transfer method |
| WinSCP local installation and archive | Not confirmed |
| SSH key registration | Not confirmed |
| Vast.ai instance rental / direct transfer / extraction | Not confirmed |
| Runtime dependencies and actual Qwen input smoke test | Pending |
| Baseline evaluation | Pending |
| Independent LoRA fine-tuning | Pending |
| PGF and raw accuracy transfer matrix | Pending |
| Prediction and mitigation | Pending |

After data transfer, implement and test model loader, training loss masking (assistant answer only, no user/image prompt loss), image ordering, marker visibility at Qwen processor resolution, and consistent evaluation parsing with answers outside model inputs. Pin model/dataset revisions, dependencies, seeds and hyperparameters. Reserve independent development/test data where applicable; source dev splits must not contaminate BLINK. Baseline before adaptation; each adapter run starts from same base and trains on a single source task. Evaluate every adapter on same held-out questions, compute raw accuracy change and PGF per seed, quantify uncertainty and report limitations. No exact transfer results or successful prediction method exist yet in this workflow.

### Evidence limits for this update

Current update is a record of this conversation and actual attached local scripts/JSONs, not an independent inspection of Hugging Face, Vast.ai, user's PC or all raw images. The prior assistant mentioned external docs during upload guidance; links above are reference entry points, not newly verified live instructions in this handover. Confirm current API/menu specifics when needed. The 13-task question counts and proposed training schedule are historical discussion, not approved experimental facts. No credentials stored. Previous 11 December handover is preserved in full after the new script appendix. For transfer inventory exact report after optional audit restoration, HF upload report, WinSCP setup, actual instance details and later results, ask for actual evidence only when needed.

## Appendix C — Exact Hugging Face upload script snapshots

The following are the exact available script files supplied during this conversation. Original script is retained for historical diagnosis; fixed script is the active HF route. Neither should be needed for direct SFTP. The user's possible local edits to batch size are not reflected in these snapshots. See the historical handover below for all dataset preparation scripts.

### `upload_vlm_v2.py`

```python
"""Upload only the verified V2 inventory; rerun to resume by path and size."""
import argparse
import json
from pathlib import Path


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('bucket', help='owner/vlm-negative-transfer-v2')
    args = parser.parse_args()
    if args.bucket.count('/') != 1 or args.bucket.split('/')[1] != 'vlm-negative-transfer-v2':
        raise SystemExit('Use the new bucket ID: owner/vlm-negative-transfer-v2')
    from huggingface_hub import batch_bucket_files, list_bucket_tree, list_buckets
    root = Path.cwd().resolve()
    report = json.loads((root / 'reports/transfer_v2_report.json').read_text(encoding='utf-8'))
    paths = [s.strip() for s in (root / 'transfer_files_v2.txt').read_text(encoding='utf-8').splitlines() if s.strip()]
    sizes = {}
    for rel in paths:
        p = root / rel
        if Path(rel).is_absolute() or not p.resolve().is_relative_to(root) or not p.is_file():
            raise ValueError(f'Invalid or missing file: {rel}')
        if rel in sizes:
            raise ValueError(f'Duplicate inventory path: {rel}')
        sizes[rel] = p.stat().st_size
    if len(sizes) != report['total_files'] or sum(sizes.values()) != report['total_bytes']:
        raise ValueError('Inventory differs from report. Rerun create_transfer_list_v2.py first.')
    bucket = next((b for b in list_buckets(namespace=args.bucket.split('/')[0]) if b.id == args.bucket), None)
    if bucket is None or not bucket.private:
        raise SystemExit('New bucket not found or not private. Check the bucket before uploading.')
    def remote_sizes():
        return {f.path: f.size for f in list_bucket_tree(args.bucket, recursive=True) if f.type == 'file'}
    remote = remote_sizes()
    extra = set(remote) - set(sizes)
    if extra:
        raise SystemExit(f'Unexpected remote files ({len(extra)}). No upload attempted; use the dedicated new bucket.')
    pending = [p for p in paths if remote.get(p) != sizes[p]]
    print(f'Inventory: {len(paths):,} files, {sum(sizes.values())/1e9:.3f} GB', flush=True)
    print(f'Already present with matching size: {len(paths)-len(pending):,}; to upload: {len(pending):,}', flush=True)
    for i in range(0, len(pending), 128):
        chunk = pending[i:i+128]
        batch_bucket_files(args.bucket, add=[(str(root / p), p) for p in chunk])
        print(f'Processed {min(i+len(chunk), len(pending)):,}/{len(pending):,} pending files', flush=True)
    remote = remote_sizes()
    missing = [p for p in paths if remote.get(p) != sizes[p]]
    extra = sorted(set(remote) - set(sizes))
    out = {'bucket': args.bucket, 'expected_files': len(sizes), 'remote_files': len(remote), 'expected_bytes': sum(sizes.values()), 'remote_bytes': sum(remote.values()), 'missing_or_size_mismatch': missing, 'unexpected_files': extra, 'verified_by': 'path_and_size_only', 'passed': not missing and not extra}
    (root / 'reports/upload_v2_report.json').write_text(json.dumps(out, indent=2), encoding='utf-8')
    print(json.dumps(out, indent=2))
    if not out['passed']:
        raise SystemExit('Remote verification failed; review report and rerun if appropriate.')
    print('UPLOAD INVENTORY VERIFIED (path and size).')


if __name__ == '__main__':
    main()

```

### `upload_vlm_v2_fixed.py`

```python
"""Upload only the verified V2 inventory; rerun to resume by path and size."""
import argparse
import json
from pathlib import Path


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('bucket', help='owner/vlm-exp-dec11')
    args = parser.parse_args()
    if args.bucket != 'Bilash911/vlm-exp-dec11':
        raise SystemExit('Use the new bucket ID: Bilash911/vlm-exp-dec11')
    from huggingface_hub import batch_bucket_files, list_bucket_tree, list_buckets
    root = Path.cwd().resolve()
    report = json.loads((root / 'reports/transfer_v2_report.json').read_text(encoding='utf-8'))
    paths = [s.strip() for s in (root / 'transfer_files_v2.txt').read_text(encoding='utf-8').splitlines() if s.strip()]
    sizes = {}
    for rel in paths:
        p = root / rel
        if Path(rel).is_absolute() or not p.resolve().is_relative_to(root) or not p.is_file():
            raise ValueError(f'Invalid or missing file: {rel}')
        if rel in sizes:
            raise ValueError(f'Duplicate inventory path: {rel}')
        sizes[rel] = p.stat().st_size
    if len(sizes) != report['total_files'] or sum(sizes.values()) != report['total_bytes']:
        raise ValueError('Inventory differs from report. Rerun create_transfer_list_v2.py first.')
    bucket = next((b for b in list_buckets(namespace=args.bucket.split('/')[0]) if b.id == args.bucket), None)
    if bucket is None or not bucket.private:
        raise SystemExit('New bucket not found or not private. Check the bucket before uploading.')
    def remote_sizes():
        return {f.path: f.size for f in list_bucket_tree(args.bucket, recursive=True) if f.type == 'file'}
    remote = remote_sizes()
    extra = set(remote) - set(sizes)
    if extra:
        raise SystemExit(f'Unexpected remote files ({len(extra)}). No upload attempted; use the dedicated new bucket.')
    pending = [p for p in paths if remote.get(p) != sizes[p]]
    print(f'Inventory: {len(paths):,} files, {sum(sizes.values())/1e9:.3f} GB', flush=True)
    print(f'Already present with matching size: {len(paths)-len(pending):,}; to upload: {len(pending):,}', flush=True)
    for i in range(0, len(pending), 128):
        chunk = pending[i:i+128]
        batch_bucket_files(args.bucket, add=[(str(root / p), p) for p in chunk])
        print(f'Processed {min(i+len(chunk), len(pending)):,}/{len(pending):,} pending files', flush=True)
    remote = remote_sizes()
    missing = [p for p in paths if remote.get(p) != sizes[p]]
    extra = sorted(set(remote) - set(sizes))
    out = {'bucket': args.bucket, 'expected_files': len(sizes), 'remote_files': len(remote), 'expected_bytes': sum(sizes.values()), 'remote_bytes': sum(remote.values()), 'missing_or_size_mismatch': missing, 'unexpected_files': extra, 'verified_by': 'path_and_size_only', 'passed': not missing and not extra}
    (root / 'reports/upload_v2_report.json').write_text(json.dumps(out, indent=2), encoding='utf-8')
    print(json.dumps(out, indent=2))
    if not out['passed']:
        raise SystemExit('Remote verification failed; review report and rerun if appropriate.')
    print('UPLOAD INVENTORY VERIFIED (path and size).')


if __name__ == '__main__':
    main()

```

## Appendix D — Complete prior 11 December handover (historical, verbatim)

**The current update above supersedes the following older milestone statements.**

---

# VLM research handover — updated through HPatches V2 and training export

**Snapshot:** 11 December 2026 (Bangladesh time).  
**Project:** Prediction and mitigation of negative transfer during vision-language model fine-tuning.  
**Current milestone:** V2 training export passed; transfer inventory script supplied, execution not yet confirmed.  
**Purpose:** A self-contained progress log and restart guide for a new conversation or research session.

## 0. Read this first — current state

This update supersedes the old 7 December snapshot wherever they conflict. The original handover is retained verbatim in the historical appendix, including old V1 paths, earlier proposed hyperparameters and script source. Those are historical, not the active upload configuration. Do not restart data collection, regenerate HPatches, overwrite V1, or rent a GPU yet. Use the current `training_v2/` manifests, not `training/`.

The user works in VS Code on Windows with Git Bash and an existing `.venv`. Project root: `D:/dataset preparation` (Git Bash: `/d/dataset preparation`). Preparation is CPU-side. Work in English, one step at a time, provide runnable scripts and exact commands, and check the user's actual output before moving on. Do not assume any unconfirmed execution happened.

| Stage | Status at this cutoff |
|---|---|
| Reference paper and task selection | Complete |
| VSR and NIGHTS preparation | Complete, documented validation |
| BLINK validation export | Complete, documented in prior handover |
| HPatches V1 generation | Complete; retained as backup |
| BLINK coordinate shortcut audit | Complete (40 questions) |
| HPatches excluded-scene review | Complete (35 sequences) |
| HPatches V2 plan and rendering | Complete |
| HPatches V2 geometric verification | Complete, reported 4,000/4,000 |
| HPatches V2 visual inspection | User confirmed everything looked correct |
| V2 training export | Complete, uploaded report confirms |
| V2 transfer inventory | Script supplied; result not yet received |
| Hugging Face upload / remote download | Not confirmed or started in this workflow |
| Actual model input smoke test / baseline / LoRA training | Not performed or confirmed |
| Transfer measurement / prediction / mitigation | Not performed |

## 1. Reference and experiment scope

Reference: Sachdeva et al., *Understanding Task Transfer in Vision-Language Models*, CVPR 2026, arXiv:2511.18787v2 (9 April 2026), https://arxiv.org/abs/2511.18787. Uploaded PDF: `Understanding Task Transfer in Vision-Language Models — CVPR 2026(6).pdf`. Key references: Section 4 (PDF p. 5), Figure A.11 (PDF p. 12), Appendix A.5–A.6 (PDF p. 15), Table A.4 (PDF p. 21).

| Source task | Level / granularity | Source dataset | Paper examples | Paper training duration | Our examples |
|---|---|---|---:|---|---:|
| Visual Correspondence (VC) | Low / pixel | HPatches | 6,000 | 10 epochs | 4,000 |
| Spatial Relation (SR) | Mid / image | VSR | 7,000 | 5 epochs | 4,000 |
| Visual Similarity (VS) | High / image | DreamSim NIGHTS | 15,914 | 2,500 steps | 4,000 |

Three independent source fine-tunings from the same base checkpoint per seed; six targets: VC, SR, VS, Relative Depth (RD), Art Style (AS), Forensic Detection (FD). BLINK validation split for every baseline and adapted model. Three source tasks × six evaluation tasks = 18 cells (3 diagonal, 15 off-diagonal). No crop-level task is included. This is a reduced-scale reconstruction, not an exact reproduction or an unbiased survey of all perception tasks.

### Paper reference results (not our measured results)

Qwen2.5-VL-3B PGF means from Figure A.11, verified against the uploaded figure. Selected tasks contain 9 negative and 6 positive off-diagonal relationships. This is a selection informed by existing results, not a guarantee of future negative transfer.

| Source / target | VC | SR | VS | RD | AS | FD |
|---|---:|---:|---:|---:|---:|---:|
| VC | +0.54 | -0.17 | -0.19 | +0.17 | -0.11 | -0.14 |
| SR | +0.03 | +0.20 | -0.10 | +0.34 | -0.14 | -0.17 |
| VS | +0.07 | -0.12 | +0.69 | +0.36 | +0.13 | -0.05 |

PGF(i→j) = (accuracy_after - accuracy_base) / (U_j - accuracy_base + 1e-6). Use a consistent scale (paper generally uses U=100). Report baseline and adapted accuracy, percentage-point changes, per-seed PGF, aggregate variability. Negative PGF means degradation. No local PGF values exist yet.

### Hyperparameters — decisions not yet frozen

The original handover proposed Qwen/Qwen2.5-VL-3B-Instruct, LoRA rank 8 / alpha 16, LR 1e-4, weight decay 0, warmup 0.03, cosine schedule, effective batch 16, BF16 if supported, 3 epochs and 3 seeds (42, 123, 3407). At 4,000 examples this is approximately 750 optimizer steps/run. During the 11 December review, the assistant recommended **2,500 optimizer steps per task (10 epochs at batch 16) and four seeds** as a possible equal-budget control. The user has not explicitly finalized that change. Neither schedule has been run. Do not silently treat the recommendation as an approved final configuration. Paper uses four seeds, task-dependent durations, mixed precision, LoRA and GPT-4.1 answer extraction with official BLINK evaluation code. Equal-budget training, QLoRA, or deterministic parsing would need to be reported as deviations. Consider independent source development splits and intermediate checkpoints to assess overfitting; if split off from 4,000 examples, recalculate actual steps.

## 2. Final training and evaluation dataset inventory

Source: uploaded `training_v2_export_report.json`, plus prior successful evaluation export documented in original handover.

| Task | Samples | Image references | Unique image paths | Labels | Image storage (decimal GB) |
|---|---:|---:|---:|---|---:|
| SR / VSR | 4,000 | 4,000 | 3,081 | A=2,000; B=2,000 | 0.474 |
| VS / NIGHTS | 4,000 | 12,000 | 12,000 | A=2,000; B=2,000 | 12.298 |
| VC / HPatches V2 | 4,000 | 8,000 | 8,000 | A/B/C/D=1,000 each | 13.610 |
| **Training total** | **12,000** | **24,000** | **23,081** | — | **26.383** |
| BLINK val (6 tasks) | 823 | 1,895 | Not independently established | Original choices | 2.271 (evaluation folder) |
| **Combined** | **12,823** | **25,895** | Await transfer inventory | — | **~28.654** |

Totals use the export's aggregate byte-based rounded values; summing rounded task sizes gives 26.382 GB. Unique paths are not necessarily independent visual content. The evaluation folder size is historical, and the actual transfer total will also include manifests and selected provenance reports. The raw evaluation report and raw dataset files are not attached here; the 823 samples and 1,895 references are from the earlier handover's documented execution.

### SR and VS: unchanged

- SR: official `cambridgeltl/vsr_random` train, COCO images via HF mirror. Caption-to-yes/no question conversion, label 1→A and 0→B. Initial 7,393 candidates; 68 potentially overlapping images / 137 questions removed, 7,256 remaining. Stratified by relation and label; 4,000 final. Exact/pHash screen against six BLINK val tasks. User reported manual preview complete. Potential language-only shortcut remains; text-only baseline not performed.
- VS: official DreamSim NIGHTS train CSV; reference/left/right order preserved; ≥6 votes and one-hot preference, left→A/right→B. 4,500 candidates, 4,000 balanced final. Exact/pHash screen found no exclusions against six BLINK val tasks; not proof of no leakage. Integration validates order, votes, labels, image decoding. Separate earlier visual preview confirmation is not independently available.
- No need to re-download either dataset. Full original methods and source scripts are retained in the historical appendix.

## 3. HPatches V2: chronological correction log

### 3.1 Initial concern (V1)

Original 116 sequences, 696 photos (6 each). Leakage screening used RGB hash / pHash (Hamming ≤4) against six BLINK val tasks and SIFT+FLANN+RANSAC for VC validation images. Original geometric cutoff ≥8 inliers and ratio ≥0.35. 95 sequences excluded, 21 retained. V1 generated 4,000 BLINK-style questions, 8,000 PNGs, 13.654 GB. Only 12 illumination and 9 viewpoint sequences (126 raw photos / up to 105 original reference-target pairs), with 188–192 questions per sequence. Coordinate-only nearest normalized point accuracy was 76.62% overall, 99.48% illumination, 45.96% viewpoint. This motivated auditing, not a conclusion of incorrect labels.

### 3.2 Official BLINK coordinate audit

`audit_blink_vc_shortcut.py` was missing locally. A replacement script was supplied; user completed the HTML audit and uploaded `blink_vc_coordinate_audit.json`. Seed 42; 40 randomly selected official VC validation questions, all valid. User clicked REF and A–D centers; nearest normalized Euclidean coordinate classified the answer without visual appearance matching. Recomputed from the uploaded coordinates: **37/40 = 92.5%**, three wrong, vs 25% four-way random guess. Wrong IDs: 58, 23, 60. This is a manually annotated 40-question subset of 172, not a whole-benchmark result or VLM accuracy. Coordinate proximity is a natural characteristic of this task. The V1 result was 15.88 percentage points below this sample. Therefore no artificial rotations/crops or arbitrary 25% target were adopted. Keep this audit descriptive; do not optimize training repeatedly against BLINK validation labels.

### 3.3 Original leakage report reanalysis

Uploaded `hpatches_leakage_report.json`: 2,379 match records (not unique images), 116 sequences, 95 excluded, 21 retained. Grouped by sequence: 60 exclusions had at least one `exact_or_phash` record; 35 had geometric matches only. Of the latter, 29 had maximum inliers <30 and 6 had maximum ≥30. These thresholds are diagnostic groupings, not paper rules or proof of overlap. Zero unresolved VC images means the original screen reported matches for all, not independently verified perfect matching.

Examples of likely strong matches: `i_crownnight` (hundreds of inliers, perceptual hash matches). Examples of weak geometric-only cases: `i_toy`, `v_underground`, `v_yard` (max 8 inliers). A scene-level manual review was chosen instead of relaxing cutoffs blindly.

### 3.4 Manual review of 35 excluded scenes

`audit_hpatches_exclusions.py` created `reports/hpatches_exclusion_audit/audit.html`. For each geometric-only sequence, it showed all six source images and all recorded matched BLINK images (grouped by evaluation task, idx and image field). User classified as `different_scene`, `overlap`, or `uncertain` after viewing comparisons. Uploaded `hpatches_exclusion_review.json`: **30 different, 4 overlap, 1 uncertain**. Recovered only different-scene candidates. Keep all 60 hash-evidence exclusions, the 4 overlaps (`i_boutique`, `i_crownday`, `i_pinard`, `i_greentea`), and uncertain `v_war` excluded. 65 excluded / 51 candidate allowed sequences. Manual review reduces false positives but does not establish exhaustive leakage clearance; the screen targeted validation, not test, and cannot establish no pretraining contamination.

### 3.5 V2 planning and rendering

`plan_hpatches_v2.py` cross-checks all reviewed entries, counts and stats against the original report; verifies source files and homographies exist; preserves V1 and plans separately. It refuses to overwrite existing V2 plan outputs. Uses existing `prepare_hpatches_full.py` and `prepare_hpatches_pilot.py` geometry code. Uploaded `hpatches_v2_plan_report.json` confirms 4,000 records, 51 sequences, 76–80 examples/sequence, 255 original pairs, balanced A–D, seed 42, minimum candidate separation 80 px. Geometry is generated from original HPatches images (no new artificial transformations). Resize height 1024, pixel-center-corrected matrices, H_resized = S_target × H_original × inverse(S_ref). Homography projects correct point; candidate positions and metadata preserved. Markers drawn BLINK-style.

`render_hpatches_v2.py` verified all geometry records from original homography files, rendered 8,000 annotated images in the separate V2 directory, and created a 102-example preview (two per sequence). User uploaded `hpatches_v2_final_report.json` confirming success. User then reported visual inspection found everything alright; this is user-reported, not an independent image-by-image audit by the assistant.

| Metric | V1 | V2 |
|---|---:|---:|
| Samples | 4,000 | 4,000 |
| Independent sequences | 21 | 51 |
| Original photos in selected sequences | 126 | 306 |
| Original reference-target pairs | Up to 105 | 255 verified |
| Illumination sequences / samples | 12 / 2,292 | 27 / 2,104 |
| Viewpoint sequences / samples | 9 / 1,708 | 24 / 1,896 |
| Questions per scene | 188–192 | 76–80 |
| Coordinate-only illumination accuracy | 99.48% | 99.76% |
| Coordinate-only viewpoint accuracy | 45.96% | 43.30% |
| Coordinate-only overall accuracy | 76.62% | 73.00% |
| Answer count per A/B/C/D | 1,000 | 1,000 |
| PNG files | 8,000 | 8,000 |
| Image storage | 13.654 GB | 13.610 GB |
| Geometry records verified against original homography | Not separately verified | 4,000 |
| Maximum stored projection error | Not established | 0.0 px |

Scene diversity increased 2.43× (+142.86%); coordinate shortcut fell 3.62 percentage points. Zero projection error establishes mathematical consistency, not guaranteed perceptual quality. V2 remains provisional regarding leakage. Retain original reports and V1 as backup.

### 3.6 Final training export

`export_training_data_v2.py` completed successfully, confirmed by uploaded `training_v2_export_report.json`. It reads prepared SR and VS plus `prepared/hpatches_v2/visual_correspondence.jsonl`, checks expected task/choices, labels, sample and path uniqueness, image decode, VSR mapping, NIGHTS votes and image order, V2 scene count and manifest SHA-256 against final report. Writes separate Qwen-style training manifests under `training_v2/`, with images first, user prompt, then assistant answer. No image copying. Original `training/` untouched. V2 quality status: `geometry_validated_user_reported_visual_review_passed_provisional_leakage_clearance`.

The source manifest SHA-256 recorded for V2 is identical to its plan SHA-256: `8db4efb0bd6f73ec5f6fc9934616ecefb6c9aa59a8677c73b0e414c5d672bd90`. This is a source manifest hash, not a hash of the exported Qwen training JSONL.

## 4. Active file layout

```text
D:/dataset preparation/
  .venv/                         # Windows local only
  raw/
    vsr/images/                  # transfer referenced files only
    nights/ref/                  # transfer referenced files only
    nights/distort/              # transfer referenced files only
    hpatches/hpatches-sequences-release/  # original source photos + homographies, keep local
  prepared/
    spatial_relation.jsonl       # preserve provenance locally
    visual_similarity.jsonl
    visual_correspondence.jsonl  # V1, keep unchanged
    vc_images/                   # V1, not active upload
    hpatches_allowed_sequences.json  # original 21 sequences
    hpatches_v2/
      allowed_sequences.json
      visual_correspondence_plan.jsonl
      visual_correspondence.jsonl
      images/                    # active 8,000 V2 annotated PNGs
  training/                      # original V1 export, not active
  training_v2/                   # ACTIVE training export
    spatial_relation.jsonl
    visual_similarity.jsonl
    visual_correspondence.jsonl
  evaluation/                    # unchanged official BLINK val export
    Spatial_Relation/{data.jsonl,images/}
    Visual_Similarity/{data.jsonl,images/}
    Visual_Correspondence/{data.jsonl,images/}
    Relative_Depth/{data.jsonl,images/}
    Art_Style/{data.jsonl,images/}
    Forensic_Detection/{data.jsonl,images/}
  scripts/
  reports/
    blink_vc_shortcut_audit/audit.html
    blink_vc_coordinate_audit.json
    hpatches_leakage_report.json
    hpatches_exclusion_audit/audit.html
    hpatches_exclusion_review.json
    hpatches_v2_plan_report.json
    hpatches_v2_final_report.json
    hpatches_v2_final_preview.html
    training_v2_export_report.json
    evaluation_export_report.json
    transfer_v2_report.json      # pending, expected after inventory execution
  transfer_files_v2.txt          # pending, expected after inventory execution
```

## 5. Resume exactly here — transfer inventory

The assistant supplied `create_transfer_list_v2.py` in the immediately preceding turn. The user has not yet supplied the output. Do not claim the script has run, that upload is complete, or that GPU time has begun. No upload is performed by this script.

```bash
cd '/d/dataset preparation'
source .venv/Scripts/activate
python scripts/create_transfer_list_v2.py
```

Expected outputs: `transfer_files_v2.txt`, `reports/transfer_v2_report.json`, final console message `TRANSFER INVENTORY PASSED. No data copied or uploaded.` It reads all 3 `training_v2` manifests and all 6 evaluation manifests, confirms their counts, compares evaluation manifest SHA-256 against prior evaluation report, validates relative image paths and existence, deduplicates paths, optionally includes 11 provenance reports, and reports exact bytes. Expected 9 manifests, 12,000 training samples, 823 evaluation samples, 23,081 unique training image paths. Do not guess the actual total file count or exact bytes until the report is received. The script does not re-decode every image or checksum each image, and does not package or upload data. It does not include itself or the generated transfer report in its file list. Runtime code and provenance manifests may need to be added separately.

**Next action:** Ask user to upload `reports/transfer_v2_report.json` once the command succeeds (or share actual error). Then validate that report and guide them through creating a new Hugging Face storage destination and uploading only the listed files. No prior bucket should be assumed or reused. Preserve relative paths and private access as appropriate; check dataset redistribution terms before publishing. Do not upload `.venv`, caches, V1 images, original HPatches archives, unused raw images, or entire project. Model weights should be downloaded directly on the rented GPU. Verify remote integrity before training. No access token is embedded here.

### After upload (not yet executed)

1. Freeze model revision, processor image size/token budget, library versions, training seeds and step schedule; choose source development split strategy if needed.
2. Implement and smoke-test Qwen dataset loader, processor and assistant-only loss masking; ensure visual markers survive resize and all multi-image ordering is correct. Check input batches and labels manually.
3. Implement consistent baseline evaluation on all six BLINK tasks; keep answers outside user/model input; document scoring/extraction policy and invalid-answer handling.
4. Fine-tune separate LoRA adapters from identical base weights per source/seed; never chain source tasks or train on BLINK val. Monitor source performance/overfitting, save checkpoints and exact configurations.
5. Evaluate every adapter on same 823 BLINK questions; compute accuracy and PGF matrix per seed with variability/uncertainty. Compare signs with paper reference matrix, not assume replication.
6. Design prediction and mitigation later; 15 off-diagonal relationships are limited for an independent generalized predictor. Do not tune on held-out target labels and then call it prospective prediction.

## 6. Evidence and unresolved limitations

- This handover is based on the original uploaded handover, the current conversation, uploaded JSON reports, and exact supplied scripts. It is not a raw dataset inspection. The local original photos, JSONLs, actual BLINK evaluation export report and GPU execution outputs were not all attached.
- V2 manually recovered sequences are provisionally cleared only for shown candidate matches. The original validation-only screen may miss true matches; unknown pretraining overlap is unmeasured. A separate independent test set is desirable if validation analysis influences future training.
- Coordinate-only heuristics are not VLM accuracy. HPatches includes many repeated images and illumination-only cases, so high VC accuracy may not establish genuine general visual correspondence.
- Paper source datasets and task formats match, but sizes, sampling filters, selected tasks, exact author preprocessing, training durations and evaluation extraction can differ. Describe as reduced-scale reconstruction.
- Source validation splits, text-only checks, robust answer extraction, actual model processor tests, and runtime scripts remain pending; no negative-transfer result exists.
- All scripts below are retained exactly as supplied, not newly certified. The user's reports establish execution of the audit, planning, rendering and training export; transfer inventory execution remains pending.

## 7. Evidence registry and exact current reports

The following JSON records are embedded so the key results remain accessible without the original attachments. The larger leakage report and individual audit coordinates are retained separately in the original uploaded JSON files; the summaries above capture the relevant aggregate results. Keep those files in the local `reports/` directory.


### `hpatches_exclusion_review.json`

```json
{
  "review_count": 35,
  "results": [
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_toy",
      "max_inliers": 8,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_underground",
      "max_inliers": 8,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_yard",
      "max_inliers": 8,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_apprentices",
      "max_inliers": 9,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_autannes",
      "max_inliers": 10,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_dome",
      "max_inliers": 10,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_wormhole",
      "max_inliers": 10,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_tabletop",
      "max_inliers": 11,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_yuri",
      "max_inliers": 11,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_melon",
      "max_inliers": 12,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_chestnuts",
      "max_inliers": 13,
      "matched_eval_images": 3,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_nijmegen",
      "max_inliers": 13,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_porta",
      "max_inliers": 13,
      "matched_eval_images": 9,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_kions",
      "max_inliers": 14,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_charing",
      "max_inliers": 14,
      "matched_eval_images": 4,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_war",
      "max_inliers": 14,
      "matched_eval_images": 3,
      "decision": "uncertain",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_troulos",
      "max_inliers": 15,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_calder",
      "max_inliers": 15,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_there",
      "max_inliers": 15,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_parking",
      "max_inliers": 16,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_brooklyn",
      "max_inliers": 17,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_machines",
      "max_inliers": 17,
      "matched_eval_images": 3,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_sunseason",
      "max_inliers": 17,
      "matched_eval_images": 4,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_gardens",
      "max_inliers": 18,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_yellowtent",
      "max_inliers": 19,
      "matched_eval_images": 3,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_lionday",
      "max_inliers": 20,
      "matched_eval_images": 2,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_coffeehouse",
      "max_inliers": 21,
      "matched_eval_images": 7,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_steps",
      "max_inliers": 22,
      "matched_eval_images": 1,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_duda",
      "max_inliers": 25,
      "matched_eval_images": 3,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_bird",
      "max_inliers": 32,
      "matched_eval_images": 4,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/v_tempera",
      "max_inliers": 41,
      "matched_eval_images": 11,
      "decision": "different_scene",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_boutique",
      "max_inliers": 56,
      "matched_eval_images": 4,
      "decision": "overlap",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_crownday",
      "max_inliers": 60,
      "matched_eval_images": 5,
      "decision": "overlap",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_pinard",
      "max_inliers": 72,
      "matched_eval_images": 6,
      "decision": "overlap",
      "notes": ""
    },
    {
      "sequence": "raw/hpatches/hpatches-sequences-release/i_greentea",
      "max_inliers": 96,
      "matched_eval_images": 6,
      "decision": "overlap",
      "notes": ""
    }
  ]
}
```


### `hpatches_v2_plan_report.json`

```json
{
  "samples": 4000,
  "scenes": 51,
  "answer_distribution": {
    "(D)": 1000,
    "(B)": 1000,
    "(C)": 1000,
    "(A)": 1000
  },
  "scene_distribution": {
    "i_autannes": 76,
    "i_brooklyn": 80,
    "i_castle": 80,
    "i_chestnuts": 76,
    "i_dc": 76,
    "i_dome": 80,
    "i_duda": 80,
    "i_fruits": 80,
    "i_kions": 80,
    "i_kurhaus": 76,
    "i_leuven": 76,
    "i_lionday": 76,
    "i_lionnight": 76,
    "i_londonbridge": 80,
    "i_melon": 80,
    "i_nijmegen": 80,
    "i_parking": 76,
    "i_pencils": 80,
    "i_pool": 80,
    "i_porta": 76,
    "i_school": 80,
    "i_smurf": 76,
    "i_steps": 80,
    "i_toy": 76,
    "i_troulos": 76,
    "i_yellowtent": 76,
    "i_zion": 76,
    "v_adam": 80,
    "v_apprentices": 80,
    "v_bip": 76,
    "v_bird": 80,
    "v_bricks": 76,
    "v_busstop": 80,
    "v_calder": 80,
    "v_charing": 80,
    "v_coffeehouse": 76,
    "v_courses": 80,
    "v_dirtywall": 80,
    "v_gardens": 76,
    "v_machines": 76,
    "v_pomegranate": 80,
    "v_samples": 80,
    "v_sunseason": 80,
    "v_tabletop": 80,
    "v_tempera": 80,
    "v_there": 76,
    "v_underground": 80,
    "v_woman": 80,
    "v_wormhole": 80,
    "v_yard": 80,
    "v_yuri": 80
  },
  "unique_original_pairs": 255,
  "change_types": {
    "illumination": {
      "samples": 2104,
      "scenes": 27,
      "coordinate_shortcut_accuracy": 0.9976
    },
    "viewpoint": {
      "samples": 1896,
      "scenes": 24,
      "coordinate_shortcut_accuracy": 0.433
    }
  },
  "coordinate_shortcut_accuracy": 0.73,
  "seed": 42,
  "min_candidate_separation_px": 80,
  "review_decisions": {
    "different_scene": 30,
    "uncertain": 1,
    "overlap": 4
  },
  "original_allowed_scenes": 21,
  "candidate_recovered_scenes": 30,
  "status": "provisional_manual_review_not_exhaustive_leakage_clearance"
}
```


### `hpatches_v2_final_report.json`

```json
{
  "samples": 4000,
  "scenes": 51,
  "answer_distribution": {
    "(D)": 1000,
    "(B)": 1000,
    "(C)": 1000,
    "(A)": 1000
  },
  "scene_distribution": {
    "i_autannes": 76,
    "i_brooklyn": 80,
    "i_castle": 80,
    "i_chestnuts": 76,
    "i_dc": 76,
    "i_dome": 80,
    "i_duda": 80,
    "i_fruits": 80,
    "i_kions": 80,
    "i_kurhaus": 76,
    "i_leuven": 76,
    "i_lionday": 76,
    "i_lionnight": 76,
    "i_londonbridge": 80,
    "i_melon": 80,
    "i_nijmegen": 80,
    "i_parking": 76,
    "i_pencils": 80,
    "i_pool": 80,
    "i_porta": 76,
    "i_school": 80,
    "i_smurf": 76,
    "i_steps": 80,
    "i_toy": 76,
    "i_troulos": 76,
    "i_yellowtent": 76,
    "i_zion": 76,
    "v_adam": 80,
    "v_apprentices": 80,
    "v_bip": 76,
    "v_bird": 80,
    "v_bricks": 76,
    "v_busstop": 80,
    "v_calder": 80,
    "v_charing": 80,
    "v_coffeehouse": 76,
    "v_courses": 80,
    "v_dirtywall": 80,
    "v_gardens": 76,
    "v_machines": 76,
    "v_pomegranate": 80,
    "v_samples": 80,
    "v_sunseason": 80,
    "v_tabletop": 80,
    "v_tempera": 80,
    "v_there": 76,
    "v_underground": 80,
    "v_woman": 80,
    "v_wormhole": 80,
    "v_yard": 80,
    "v_yuri": 80
  },
  "unique_original_pairs": 255,
  "change_types": {
    "illumination": {
      "samples": 2104,
      "scenes": 27,
      "coordinate_shortcut_accuracy": 0.9976
    },
    "viewpoint": {
      "samples": 1896,
      "scenes": 24,
      "coordinate_shortcut_accuracy": 0.433
    }
  },
  "coordinate_shortcut_accuracy": 0.73,
  "seed": 42,
  "min_candidate_separation_px": 80,
  "storage_gb": 13.61,
  "annotated_images": 8000,
  "geometry_records_verified": 4000,
  "unique_original_pairs_verified": 255,
  "max_projection_error_px": 0.0,
  "coordinate_accuracy_recalculated": 0.73,
  "plan_sha256": "8db4efb0bd6f73ec5f6fc9934616ecefb6c9aa59a8677c73b0e414c5d672bd90",
  "manifest_sha256": "8db4efb0bd6f73ec5f6fc9934616ecefb6c9aa59a8677c73b0e414c5d672bd90",
  "manual_preview_samples": 102,
  "status": "rendered_geometry_validated_manual_quality_review_pending_provisional_leakage_clearance"
}
```


### `training_v2_export_report.json`

```json
{
  "spatial_relation": {
    "samples": 4000,
    "unique_images": 3081,
    "image_references": 4000,
    "answer_distribution": {
      "(B)": 2000,
      "(A)": 2000
    },
    "image_storage_gb": 0.474,
    "source_sha256": "0af27df9ba0b73404de7a62ed49daa4fb5921a7bde23354ec787d4f9a5aa54b3"
  },
  "visual_similarity": {
    "samples": 4000,
    "unique_images": 12000,
    "image_references": 12000,
    "answer_distribution": {
      "(A)": 2000,
      "(B)": 2000
    },
    "image_storage_gb": 12.298,
    "source_sha256": "5d073d3955982684233e5a9fbda440079a1686600a4377bf7af23602a33e6893"
  },
  "visual_correspondence": {
    "samples": 4000,
    "unique_images": 8000,
    "image_references": 8000,
    "answer_distribution": {
      "(D)": 1000,
      "(B)": 1000,
      "(C)": 1000,
      "(A)": 1000
    },
    "image_storage_gb": 13.61,
    "source_sha256": "8db4efb0bd6f73ec5f6fc9934616ecefb6c9aa59a8677c73b0e414c5d672bd90",
    "quality_status": "geometry_validated_user_reported_visual_review_passed_provisional_leakage_clearance",
    "coordinate_shortcut_accuracy": 0.73,
    "geometry_records_verified": 4000,
    "scenes": 51
  },
  "total": {
    "samples": 12000,
    "unique_images": 23081,
    "image_storage_gb": 26.383
  }
}
```


## 8. Exact new Python scripts (11 December update)

Save each file in the local `scripts/` folder if missing. Do not rerun successfully completed steps merely because they are included. The original helper scripts needed by V2 are preserved in the historical appendix.


### `audit_blink_vc_shortcut.py`

```python
"""Offline BLINK VC coordinate-only audit using previously exported data.
Run from project root. No downloads or modifications to dataset files.
"""
import json
import random
import re
import os
from pathlib import Path
from urllib.parse import quote

PROJECT = Path.cwd().resolve()
MANIFEST = PROJECT / 'evaluation' / 'Visual_Correspondence' / 'data.jsonl'
ROOT = PROJECT / 'reports' / 'blink_vc_shortcut_audit'
if not MANIFEST.is_file():
    raise SystemExit(f'Missing evaluation manifest: {MANIFEST}\nRun from the dataset preparation project root.')
rows = [json.loads(line) for line in MANIFEST.read_text(encoding='utf-8-sig').splitlines() if line.strip()]
if not rows:
    raise SystemExit('Evaluation manifest is empty.')
indices = random.Random(42).sample(range(len(rows)), min(40, len(rows)))
items = []
for index in indices:
    r = rows[index]
    if r.get('split', 'val') != 'val':
        raise ValueError(f'Unexpected split: {r.get("split")}')
    images = r.get('images') or [c['image'] for m in r['messages'] if m['role']=='user' for c in m['content'] if c['type']=='image']
    if len(images) != 2:
        raise ValueError(f'Expected two images: {r["idx"]}')
    paths = []
    for p in images:
        path = (PROJECT / p).resolve()
        if not path.is_relative_to(PROJECT) or not path.is_file():
            raise ValueError(f'Invalid or missing image: {path}')
        paths.append(quote(Path(os.path.relpath(path, ROOT)).as_posix(), safe='/'))
    ans = re.fullmatch(r'\(?([ABCD])\)?', str(r['answer']).strip(), re.I)
    if not ans:
        raise ValueError(f'Unexpected answer: {r["answer"]}')
    items.append({'idx': str(r['idx']), 'images': paths, 'answer': ans.group(1).upper()})
ROOT.mkdir(parents=True, exist_ok=True)
page = '''<!doctype html><meta charset="utf-8"><title>BLINK coordinate baseline audit</title>
<style>body{font:16px Arial;max-width:1200px;margin:24px auto;padding:0 14px;background:#f4f5f7;color:#222} .pair{display:grid;grid-template-columns:1fr 1fr;gap:12px;align-items:start} .frame{position:relative} img{display:block;width:100%;height:auto;cursor:crosshair} #dot{position:absolute;display:none;pointer-events:none;width:18px;height:18px;border:3px solid cyan;border-radius:50%;box-shadow:0 0 3px black;transform:translate(-50%,-50%)} button{padding:10px 18px;margin:4px;cursor:pointer} #status{font-weight:bold} </style>
<h1>BLINK Visual Correspondence: coordinate-only audit</h1><p>Click the center of REF on the left, then click the centers of A, B, C and D on the right in that order. The script calculates the nearest candidate in normalized coordinates automatically. The score is hidden until the end. Skip any unreadable example.</p>
<p id="status"></p><div class="pair"><div><b>Reference</b><div class="frame"><img id="ref"></div></div><div><b>Target</b><div class="frame"><img id="target"><div id="dot"></div></div></div></div><p id="step"></p><p id="buttons"><button onclick="resetClicks()">Reset clicks</button><button onclick="finish(null)">Skip</button></p><p id="result"></p><button id="download" hidden>Save audit results</button>
<script>const items=__ITEMS__; let k=0, origin=null, points=[], results=[]; const letters=['A','B','C','D'],ref=document.getElementById('ref'),target=document.getElementById('target'),dot=document.getElementById('dot'),step=document.getElementById('step');
function resetClicks(){origin=null;points=[];dot.style.display='none';step.textContent='Click REF on the left image.';}
function show(){resetClicks();if(k===items.length){document.getElementById('buttons').hidden=true;document.querySelector('.pair').style.display='none';step.textContent='';let valid=results.filter(x=>x.prediction!==null), correct=valid.filter(x=>x.correct).length;document.getElementById('status').textContent='Audit complete';document.getElementById('result').textContent=`Correct: ${correct}/${valid.length}; skipped: ${results.length-valid.length}; coordinate-only accuracy: ${valid.length?(100*correct/valid.length).toFixed(2)+'%':'N/A'}`;document.getElementById('download').hidden=false;return;}document.getElementById('status').textContent=`Sample ${k+1} / ${items.length} — ${items[k].idx}`;ref.src=items[k].images[0];target.src=items[k].images[1];}
function coords(e,im){let r=im.getBoundingClientRect();return [(e.clientX-r.left)/r.width,(e.clientY-r.top)/r.height];}
ref.onclick=e=>{if(k>=items.length)return;origin=coords(e,ref);points=[];dot.style.left=(100*origin[0])+'%';dot.style.top=(100*origin[1])+'%';dot.style.display='none';step.textContent='Click the center of A on the right image.';};
target.onclick=e=>{if(!origin||k>=items.length)return;points.push(coords(e,target));if(points.length===4){let d=points.map(p=>Math.hypot(p[0]-origin[0],p[1]-origin[1]));finish(letters[d.indexOf(Math.min(...d))]);}else{step.textContent='Click the center of '+letters[points.length]+' on the right image.';}};
function finish(p){if(k>=items.length)return;results.push({idx:items[k].idx,prediction:p,answer:items[k].answer,correct:p===items[k].answer,reference_xy:origin,candidate_xy:points});k++;show();}
document.getElementById('download').onclick=()=>{let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify({seed:42,split:'val',sample_count:items.length,valid_count:results.filter(x=>x.prediction!==null).length,correct_count:results.filter(x=>x.correct).length,coordinate_accuracy:results.filter(x=>x.prediction!==null).length ? results.filter(x=>x.correct).length/results.filter(x=>x.prediction!==null).length : null,results},null,2)],{type:'application/json'}));a.download='blink_vc_coordinate_audit.json';a.click();URL.revokeObjectURL(a.href);};show();</script>'''
(ROOT / 'audit.html').write_text(page.replace('__ITEMS__', json.dumps(items).replace('</','<\\/')), encoding='utf-8')
print('Audit generated:', (ROOT / 'audit.html').resolve())
print('Samples:', len(items))
```


### `audit_hpatches_exclusions.py`

```python
"""Read-only HPatches exclusion audit. Run from project root; requires Pillow."""
import argparse
import collections
import html
import json
from pathlib import Path
from PIL import Image


def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument('--root', type=Path, default=Path.cwd())
    args = ap.parse_args()
    root = args.root.resolve()
    report = json.loads((root/'reports/hpatches_leakage_report.json').read_text(encoding='utf-8'))
    out = root/'reports/hpatches_exclusion_audit'
    assets = out/'images'
    assets.mkdir(parents=True, exist_ok=True)
    grouped = collections.defaultdict(list)
    for m in report['matches']:
        grouped[m['sequence']].append(m)
    cases = [(s, ms) for s, ms in grouped.items() if not any(m['reason']=='exact_or_phash' for m in ms)]
    cases.sort(key=lambda item: (max(m.get('inliers',0) for m in item[1]),item[0]))
    cache = {}
    def preview(path):
        path = path.resolve()
        if path in cache: return cache[path]
        if not path.is_file(): raise FileNotFoundError(path)
        name = f'{len(cache):04d}.jpg'
        with Image.open(path) as im:
            im = im.convert('RGB')
            im.thumbnail((1400,1400),Image.Resampling.LANCZOS)
            im.save(assets/name,quality=90)
        url = 'images/'+name
        cache[path]=url
        return url
    def tile(path,caption):
        u=preview(path)
        return f'<figure><a href="{u}" target="_blank"><img loading="lazy" src="{u}"></a><figcaption>{html.escape(caption)}</figcaption></figure>'
    parts=[]; metadata=[]
    for i,(s,ms) in enumerate(cases):
        scene=Path(s).name
        peak=max(m.get('inliers',0) for m in ms)
        seqdir=root/s
        raw=[seqdir/f'{j}.ppm' for j in range(1,7)]
        per_eval=collections.defaultdict(list)
        for m in ms:
            per_eval[(m['task'],m['idx'],m['field'])].append(m)
        review=[]
        for (task,idx,field),matches in sorted(per_eval.items()):
            num=int(field.rsplit('_',1)[1])
            path=root/'evaluation'/task/'images'/f'{idx}_{num}.png'
            b=max(matches,key=lambda m:m.get('inliers',0))
            cap=f'{idx} | {field} | {b.get("inliers",0)} inliers | ratio {b.get("inlier_ratio",0):.2f}'
            review.append(tile(path,cap))
        source=''.join(tile(p,p.name) for p in raw)
        choices=f'<label><input type="radio" name="s{i}" value="different_scene">All shown matches are different scenes</label><label><input type="radio" name="s{i}" value="overlap">Any same scene / same physical visual content</label><label><input type="radio" name="s{i}" value="uncertain" checked>Uncertain / not reviewed</label>'
        parts.append(f'<section><h2>{i+1}. {html.escape(scene)} — max {peak} inliers</h2><h3>Original HPatches images (all six)</h3><div class="grid">{source}</div><h3>Matched BLINK evaluation images ({len(review)})</h3><div class="grid">{"".join(review)}</div><div class="choices">{choices}<label>Notes <textarea id="n{i}" rows="2"></textarea></label></div></section>')
        metadata.append({'sequence':s,'max_inliers':peak,'matched_eval_images':len(review)})
    meta=json.dumps(metadata).replace('<','\\u003c')
    page='''<!doctype html><html lang="en"><meta charset="utf-8"><title>HPatches exclusion audit</title><style>body{font:16px system-ui;max-width:1400px;margin:auto;padding:20px;background:#f4f5f7;color:#18212a}section{background:white;border:1px solid #ccd2da;padding:18px;margin:20px 0;border-radius:8px}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:12px}figure{margin:0}img{width:100%;height:220px;object-fit:contain;background:#eee}figcaption{font-size:12px;overflow-wrap:anywhere}.choices label{display:block;margin:12px 0}textarea{display:block;width:95%}button{padding:12px 18px;cursor:pointer}header{position:sticky;top:0;background:#f4f5f7;padding:8px 0;border-bottom:1px solid #ccc}</style><header><b>HPatches exclusion audit</b> &nbsp; <button onclick="save()">Save review JSON</button> <span id="progress"></span></header><p>Compare every displayed BLINK image against all six source images. Click images for larger views. Mark overlap even if the viewpoint, lighting, cropping or annotations differ. If uncertain, leave uncertain. No scene is automatically restored. These are candidate exclusions, not a fresh exhaustive leakage scan.</p>'''+''.join(parts)+'''<script>const meta='''+meta+''';function collect(){return meta.map((x,i)=>({...x,decision:document.querySelector('input[name="s'+i+'"]:checked').value,notes:document.getElementById('n'+i).value}));}function refresh(){let r=collect();document.getElementById('progress').textContent=r.filter(x=>x.decision!=='uncertain').length+'/'+r.length+' resolved';}function save(){let r=collect();let a=document.createElement('a');let u=URL.createObjectURL(new Blob([JSON.stringify({review_count:r.length,results:r},null,2)],{type:'application/json'}));a.href=u;a.download='hpatches_exclusion_review.json';a.click();setTimeout(()=>URL.revokeObjectURL(u),1000);}document.addEventListener('change',refresh);refresh();</script></html>'''
    (out/'audit.html').write_text(page,encoding='utf-8')
    print(f'Scenes for review: {len(cases)}')
    print(f'Unique preview images: {len(cache)}')
    print(f'Open: {out / "audit.html"}')
    print('Original dataset files unchanged. No scenes restored.')

if __name__=='__main__': main()
```


### `plan_hpatches_v2.py`

```python
"""Prepare an expanded HPatches candidate plan without modifying existing data."""
import argparse
import collections
import json
from pathlib import Path
import prepare_hpatches_full as full

def load(p):
    return json.loads(p.read_text(encoding="utf-8-sig"))

def main():
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("--review", type=Path, default=Path("reports/hpatches_exclusion_review.json"))
    ap.add_argument("--samples", type=int, default=4000)
    args = ap.parse_args()
    if args.samples <= 0 or args.samples % 4:
        raise ValueError("Samples must be positive and divisible by 4.")
    report = load(Path("reports/hpatches_leakage_report.json"))
    review = load(args.review)
    old = set(load(Path("prepared/hpatches_allowed_sequences.json")))
    norm = lambda x: Path(x).as_posix()
    old = {norm(x) for x in old}
    excluded = {norm(x) for x in report["excluded_sequence_names"]}
    groups = collections.defaultdict(list)
    for m in report["matches"]:
        groups[norm(m["sequence"])].append(m)
    geo = {s for s, ms in groups.items() if all(m["reason"] == "geometric_match" for m in ms)}
    decisions = {}
    for row in review["results"]:
        s = norm(row["sequence"])
        if s in decisions or s not in geo or row["decision"] not in {"different_scene", "overlap", "uncertain"}:
            raise ValueError(f"Unexpected review entry: {s}")
        ms = groups[s]
        if row["max_inliers"] != max(m["inliers"] for m in ms) or row["matched_eval_images"] != len({(m["task"],m["idx"],m["field"]) for m in ms}):
            raise ValueError(f"Review/report mismatch: {s}")
        decisions[s] = row["decision"]
    if set(decisions) != geo or review["review_count"] != len(decisions):
        raise ValueError("Review does not cover the original geometric-only exclusions.")
    if old & excluded or set(groups) != excluded or len(old) != report["remaining_sequences"] or len(old | excluded) != report["original_sequences"]:
        raise ValueError("Original allowed list and leakage report disagree.")
    recovered = {s for s, d in decisions.items() if d == "different_scene"}
    candidates = sorted(old | recovered)
    for s in candidates:
        for name in [f"{j}.ppm" for j in range(1, 7)] + [f"H_1_{j}" for j in range(2, 7)]:
            if not (Path(s)/name).is_file():
                raise FileNotFoundError(Path(s)/name)
    out = Path("prepared/hpatches_v2")
    out.mkdir(parents=True, exist_ok=True)
    allowed = out/"allowed_sequences.json"
    plan = out/"visual_correspondence_plan.jsonl"
    plan_report = Path("reports/hpatches_v2_plan_report.json")
    if allowed.exists() or plan.exists() or plan_report.exists():
        raise FileExistsError("V2 outputs already exist. Preserve them; do not overwrite an existing plan.")
    allowed.write_text(json.dumps(candidates, indent=2), encoding="utf-8")
    print("Original allowed scenes:", len(old), flush=True)
    print("Manually cleared candidate scenes:", len(recovered), flush=True)
    print("Expanded candidate scenes:", len(candidates), flush=True)
    print("Planning only; no annotated images will be generated.", flush=True)
    full.ALLOWED = allowed
    full.OUT = out/"images"
    try:
        records = full.build_plan(args.samples)
    except Exception:
        allowed.unlink(missing_ok=True)
        raise
    result = full.summary(records)
    result["review_decisions"] = dict(collections.Counter(decisions.values()))
    result["original_allowed_scenes"] = len(old)
    result["candidate_recovered_scenes"] = len(recovered)
    result["status"] = "provisional_manual_review_not_exhaustive_leakage_clearance"
    plan.write_text("".join(json.dumps(r)+"\n" for r in records), encoding="utf-8")
    plan_report.write_text(json.dumps(result, indent=2), encoding="utf-8")
    print(json.dumps(result, indent=2))
    print("PLAN COMPLETE. Original HPatches files unchanged. Upload:", plan_report)

if __name__ == "__main__":
    main()
```


### `render_hpatches_v2.py`

```python
"""Render the existing HPatches V2 plan separately from V1.
Run from the dataset preparation project root with the original scripts present.
"""
import json
import hashlib
import random
import html
import sys
from collections import Counter, defaultdict
from pathlib import Path
import numpy as np
import prepare_hpatches_full as full
import prepare_hpatches_pilot as pilot

ROOT = Path('prepared/hpatches_v2')
PLAN = ROOT / 'visual_correspondence_plan.jsonl'
ALLOWED = ROOT / 'allowed_sequences.json'
IMAGES = ROOT / 'images'
REPORT = Path('reports/hpatches_v2_final_report.json')
PREVIEW = Path('reports/hpatches_v2_final_preview.html')
MANIFEST = ROOT / 'visual_correspondence.jsonl'


def require(ok, msg):
    if not ok:
        raise ValueError(msg)


def validate_geometry(records, allowed):
    groups = defaultdict(list)
    paths = set()
    for r in records:
        idx = r['idx']
        src = tuple(Path(p) for p in r['source_paths'])
        require(len(src) == 2 and src[0].parent == src[1].parent, f'{idx}: invalid source pair')
        require(src[0].parent.resolve() in allowed, f'{idx}: unapproved sequence')
        require(src[0].name == '1.ppm' and src[1].name in {f'{j}.ppm' for j in range(2,7)}, f'{idx}: source names')
        require(r['sequence'] == src[0].parent.name, f'{idx}: sequence mismatch')
        require(Path(r['homography_file']).resolve() == (src[0].parent / f'H_1_{src[1].stem}').resolve(), f'{idx}: homography path')
        require(r['task'] == 'Visual_Correspondence' and r['answer'] in {'(A)','(B)','(C)','(D)'}, f'{idx}: task or answer')
        require(r['choices'] == [f'Point {c}' for c in 'ABCD'] and r['prompt'] == pilot.PROMPT, f'{idx}: prompt or choices')
        require(Path(idx).name == idx and idx.startswith('train_VC_'), f'{idx}: unsafe ID')
        expected = [IMAGES / f'{idx}_ref.png', IMAGES / f'{idx}_target.png']
        require([Path(p).resolve() for p in r['images']] == [p.resolve() for p in expected], f'{idx}: output path mismatch')
        for p in expected:
            require(p.resolve() not in paths, f'{idx}: duplicate output path')
            paths.add(p.resolve())
        groups[src].append(r)
    shortcut_correct = 0
    max_error = 0.0
    for (a,b), rows in sorted(groups.items()):
        ref,S1 = pilot.resized(a)
        tgt,S2 = pilot.resized(b)
        H = S2 @ np.loadtxt(a.parent / f'H_1_{b.stem}') @ np.linalg.inv(S1)
        require(H.shape == (3,3) and np.isfinite(H).all(), f'{a.parent}: invalid homography')
        wh1 = np.array([ref.shape[1],ref.shape[0]], dtype=float)
        wh2 = np.array([tgt.shape[1],tgt.shape[0]], dtype=float)
        for r in rows:
            idx = r['idx']
            p = np.asarray(r['reference_point_xy'], dtype=float)
            q = np.asarray(r['correct_target_xy'], dtype=float)
            require(set(r['candidate_points_xy']) == set('ABCD'), f'{idx}: candidate labels')
            cs = np.array([r['candidate_points_xy'][c] for c in 'ABCD'],dtype=float)
            require(p.shape == (2,) and q.shape == (2,) and cs.shape == (4,2), f'{idx}: geometry shape')
            require(np.isfinite(p).all() and np.isfinite(q).all() and np.isfinite(cs).all(), f'{idx}: nonfinite coordinates')
            require(pilot.inside(p, ref.shape) and all(pilot.inside(c,tgt.shape) for c in cs), f'{idx}: point outside safe image area')
            require(r['image_height'] == pilot.HEIGHT, f'{idx}: image height')
            require(np.allclose(H, np.asarray(r['resized_homography']),rtol=1e-9,atol=1e-8), f'{idx}: stored homography mismatch')
            h = H @ np.r_[p,1.0]
            require(abs(h[2]) > 1e-9, f'{idx}: singular projection')
            err = float(np.linalg.norm(h[:2]/h[2]-q))
            max_error = max(max_error,err)
            require(err < 1e-5, f'{idx}: projection error {err}')
            label = 'ABCD'.index(r['answer'][1])
            require(np.linalg.norm(cs[label]-q) < 1e-6, f'{idx}: answer does not match projected point')
            require(all(np.linalg.norm(cs[i]-cs[j]) >= pilot.SEPARATION-1e-8 for i in range(4) for j in range(i+1,4)), f'{idx}: candidates too close')
            near = int(np.argmin(np.linalg.norm(cs/wh2-p/wh1,axis=1))) == label
            require(near == r['coordinate_shortcut_correct'], f'{idx}: shortcut mismatch')
            shortcut_correct += int(near)
    return {'geometry_records_verified':len(records),'unique_original_pairs_verified':len(groups),'max_projection_error_px':max_error,'coordinate_accuracy_recalculated':shortcut_correct/len(records)}


def make_preview(records):
    rng = random.Random(42)
    grouped = defaultdict(list)
    for r in records: grouped[r['sequence']].append(r)
    cards=[]
    for seq, rows in sorted(grouped.items()):
        for r in rng.sample(rows, min(2,len(rows))):
            imgs = ''.join(f'<img loading="lazy" src="{html.escape(Path(p).resolve().as_uri(),quote=True)}">' for p in r['images'])
            cards.append(f'<section><h3>{html.escape(r["idx"])}</h3><div>{imgs}</div><p>Expected answer: <b>{html.escape(r["answer"])}</b></p></section>')
    PREVIEW.write_text('<!doctype html><meta charset="utf-8"><title>HPatches V2 review</title><style>body{font-family:Arial;margin:20px;background:#eee}section{background:white;padding:16px;margin:16px 0}section div{display:grid;grid-template-columns:1fr 1fr;gap:12px}img{width:100%;height:auto}</style><h1>HPatches V2: two examples per sequence</h1><p>Check reference and target point correspondence, correct answer, visible labels and distractors.</p>'+''.join(cards),encoding='utf-8')


def main():
    if len(sys.argv) != 1:
        raise SystemExit('Run without arguments: python scripts/render_hpatches_v2.py')
    records = [json.loads(l) for l in PLAN.read_text(encoding='utf-8').splitlines() if l.strip()]
    allowed = {Path(p).resolve() for p in json.loads(ALLOWED.read_text(encoding='utf-8'))}
    require(len(allowed)==51 and len(records)==4000 and len({r['idx'] for r in records})==4000,'Expected 51 allowed scenes and 4,000 unique records')
    require(Counter(r['answer'] for r in records)=={f'({c})':1000 for c in 'ABCD'},'Answer imbalance')
    expected = json.loads(Path('reports/hpatches_v2_plan_report.json').read_text(encoding='utf-8'))
    actual = full.summary(records)
    require(all(expected.get(k)==v for k,v in actual.items()),'Plan differs from reviewed report')
    require(len({r['sequence'] for r in records})==51 and actual['unique_original_pairs']==255,'Scene/pair count mismatch')
    print('Validating all planned coordinates against original homography files...',flush=True)
    geometry = validate_geometry(records,allowed)
    print(json.dumps(geometry,indent=2),flush=True)
    # Reuse the original renderer but redirect every output path to V2.
    full.ALLOWED = ALLOWED
    full.OUT = IMAGES
    full.PLAN = PLAN
    full.PLAN_ID = IMAGES / '.plan_sha256'
    full.MANIFEST = MANIFEST
    full.REPORT = REPORT
    full.PREVIEW = PREVIEW
    full.PLAN_REPORT = Path('reports/hpatches_v2_render_plan_report.json')
    full.main()
    make_preview(records)
    result=json.loads(REPORT.read_text(encoding='utf-8'))
    result.update(geometry)
    result['plan_sha256']=hashlib.sha256(PLAN.read_bytes()).hexdigest()
    result['manifest_sha256']=hashlib.sha256(MANIFEST.read_bytes()).hexdigest()
    result['manual_preview_samples']=102
    result['status']='rendered_geometry_validated_manual_quality_review_pending_provisional_leakage_clearance'
    REPORT.write_text(json.dumps(result,indent=2),encoding='utf-8')
    print('V2 COMPLETE. Original V1 files unchanged.')
    print('Report:',REPORT,'\nPreview:',PREVIEW)

if __name__ == '__main__': main()
```


### `export_training_data_v2.py`

```python
"""Validate and export separate portable Qwen-style training manifests.
Run from the dataset preparation project root. Does not copy or alter images.
"""
import json
import hashlib
from pathlib import Path
from collections import Counter
from PIL import Image
from tqdm import tqdm

ROOT = Path.cwd().resolve()
OUT = ROOT / 'training_v2'
REPORT = ROOT / 'reports' / 'training_v2_export_report.json'
TASKS = {
    'spatial_relation': ('Spatial_Relation', 1, ['yes', 'no']),
    'visual_similarity': ('Visual_Similarity', 3, ['the second image', 'the third image']),
    'visual_correspondence': ('Visual_Correspondence', 2, ['Point A', 'Point B', 'Point C', 'Point D']),
}


def require(condition, message):
    if not condition:
        raise ValueError(message)


def build():
    all_exports, report, image_sizes = {}, {}, {}
    for name, (task, image_count, choices) in TASKS.items():
        source = ROOT / 'prepared' / f'{name}.jsonl'
        if name == 'visual_correspondence':
            source = ROOT / 'prepared/hpatches_v2/visual_correspondence.jsonl'
        data = source.read_bytes()
        if name == 'visual_correspondence':
            final = json.loads((ROOT / 'reports/hpatches_v2_final_report.json').read_text(encoding='utf-8'))
            require(hashlib.sha256(data).hexdigest() == final['manifest_sha256'], 'V2 manifest differs from validated report')
            require(final['samples'] == 4000 and final['scenes'] == 51 and final['geometry_records_verified'] == 4000 and final['annotated_images'] == 8000, 'V2 validation counts mismatch')
        rows = [json.loads(line) for line in data.decode('utf-8').splitlines() if line.strip()]
        require(len(rows) == 4000, f'{name}: expected 4000 records, got {len(rows)}')
        ids, keys, paths, exports = set(), set(), set(), []
        labels = Counter()
        for r in tqdm(rows, desc=f'Validating {name}'):
            idx = r['idx']
            require(idx not in ids, f'Duplicate ID: {idx}')
            ids.add(idx)
            require(r['task'] == task, f'Wrong task: {idx}')
            require(r['choices'] == choices, f'Wrong choices: {idx}')
            require(len(r['images']) == image_count, f'Wrong image count: {idx}')
            answer = r['answer']
            require(answer in [f'({c})' for c in 'ABCD'[:len(choices)]], f'Invalid answer: {idx}')
            require(isinstance(r['prompt'], str) and r['prompt'].strip(), f'Missing prompt: {idx}')
            require(all(f'({c}) {choice}' in r['prompt'] for c, choice in zip('ABCD', choices)), f'Prompt options mismatch: {idx}')
            if name == 'spatial_relation':
                require(r['original_label'] in (0, 1) and answer == ('(A)' if r['original_label'] == 1 else '(B)'), f'VSR label mismatch: {idx}')
            elif name == 'visual_similarity':
                votes = (r['left_vote'], r['right_vote'])
                require(votes in [(1, 0), (0, 1)] and r['votes'] >= 6 and r['split'] == 'train', f'NIGHTS annotation mismatch: {idx}')
                require(answer == ('(A)' if votes == (1, 0) else '(B)'), f'NIGHTS label mismatch: {idx}')
                require(r['images'] == [(Path('raw/nights') / p).as_posix() for p in r['source_paths']], f'NIGHTS image order mismatch: {idx}')
            rels = []
            for image in r['images']:
                p = (ROOT / image).resolve()
                require(p.is_relative_to(ROOT), f'Image outside project: {image}')
                rel = p.relative_to(ROOT).as_posix()
                if rel not in image_sizes:
                    with Image.open(p) as im:
                        im.load()
                    image_sizes[rel] = p.stat().st_size
                paths.add(rel)
                rels.append(rel)
            require(len(set(rels)) == image_count, f'Repeated image path within sample: {idx}')
            key = (tuple(rels), ' '.join(r['prompt'].lower().split()))
            require(key not in keys, f'Duplicate sample: {idx}')
            keys.add(key)
            labels[answer] += 1
            exports.append({'idx': idx, 'task': task, 'messages': [
                {'role': 'user', 'content': [{'type': 'image', 'image': p} for p in rels] + [{'type': 'text', 'text': r['prompt']}]},
                {'role': 'assistant', 'content': [{'type': 'text', 'text': answer}]},
            ]})
        expected = {f'({c})': 4000 // len(choices) for c in 'ABCD'[:len(choices)]}
        require(dict(labels) == expected, f'{name}: unexpected answer counts {labels}')
        report[name] = {'samples': len(exports), 'unique_images': len(paths), 'image_references': len(exports)*image_count,
                        'answer_distribution': dict(labels), 'image_storage_gb': round(sum(image_sizes[p] for p in paths)/1e9, 3),
                        'source_sha256': hashlib.sha256(data).hexdigest()}
        if name == 'visual_correspondence':
            require(len(paths) == 8000, 'V2 expected 8000 unique annotated image paths')
            require(all(p.startswith('prepared/hpatches_v2/images/') for p in paths), 'V2 image path mismatch')
            require(len({r['sequence'] for r in rows}) == 51, 'V2 scene count mismatch')
            report[name]['quality_status'] = 'geometry_validated_user_reported_visual_review_passed_provisional_leakage_clearance'
            report[name]['coordinate_shortcut_accuracy'] = final['coordinate_accuracy_recalculated']
            report[name]['geometry_records_verified'] = final['geometry_records_verified']
            report[name]['scenes'] = len({r['sequence'] for r in rows})
        all_exports[name] = exports
    report['total'] = {'samples': sum(len(v) for v in all_exports.values()), 'unique_images': len(image_sizes),
                       'image_storage_gb': round(sum(image_sizes.values())/1e9, 3)}
    OUT.mkdir(exist_ok=True)
    REPORT.parent.mkdir(exist_ok=True)
    for name, rows in all_exports.items():
        target = OUT / f'{name}.jsonl'
        temp = target.with_suffix('.tmp')
        with temp.open('w', encoding='utf-8') as f:
            for row in rows:
                f.write(json.dumps(row, ensure_ascii=False) + '\n')
        temp.replace(target)
    REPORT.write_text(json.dumps(report, indent=2), encoding='utf-8')
    print(json.dumps(report, indent=2))
    print('\nEXPORT PASSED. Manifests saved to training_v2/.')
    print('V1 unchanged. HPatches leakage clearance remains provisional; no training performed.')


if __name__ == '__main__':
    build()
```


### `create_transfer_list_v2.py`

```python
"""Inventory the V2 training and BLINK validation data without copying images."""
import json
from pathlib import Path
import hashlib

ROOT = Path.cwd().resolve()
TRAIN = {'spatial_relation': 4000, 'visual_similarity': 4000, 'visual_correspondence': 4000}
EVAL = ['Spatial_Relation', 'Visual_Similarity', 'Visual_Correspondence', 'Relative_Depth', 'Art_Style', 'Forensic_Detection']
files, train_images, eval_images = set(), set(), set()

def add(rel):
    p = Path(rel)
    if p.is_absolute() or not (ROOT / p).resolve().is_relative_to(ROOT):
        raise ValueError(f'Unsafe path: {rel}')
    p = (ROOT / p).resolve()
    if not p.is_file():
        raise FileNotFoundError(p)
    rel = p.relative_to(ROOT).as_posix()
    files.add(rel)
    return rel

def scan(rel, image_set):
    add(rel)
    count = 0
    for line in (ROOT / rel).read_text(encoding='utf-8').splitlines():
        if not line.strip():
            continue
        record = json.loads(line)
        images = [item['image'] for message in record['messages'] for item in message['content'] if item['type'] == 'image']
        if not images:
            raise ValueError(f'Missing images in {rel}: {record.get("idx")}')
        for p in images:
            image_set.add(add(p))
        count += 1
    return count

def main():
    eval_report = json.loads((ROOT / 'reports/evaluation_export_report.json').read_text(encoding='utf-8'))
    train_count = eval_count = 0
    for name, expected in TRAIN.items():
        n = scan(f'training_v2/{name}.jsonl', train_images)
        if n != expected:
            raise ValueError(f'{name}: {n} != {expected}')
        train_count += n
    for task in EVAL:
        rel = f'evaluation/{task}/data.jsonl'
        expected = eval_report['tasks'][task]
        if hashlib.sha256((ROOT / rel).read_bytes()).hexdigest() != expected['manifest_sha256']:
            raise ValueError(f'Evaluation manifest changed: {task}')
        n = scan(rel, eval_images)
        if n != expected['samples']:
            raise ValueError(f'{task}: unexpected count {n}')
        eval_count += n
    if len(train_images) != 23081 or eval_count != 823:
        raise ValueError('Image or evaluation count differs from validated report')
    for name in ['training_v2_export_report.json', 'evaluation_export_report.json', 'hpatches_v2_final_report.json', 'hpatches_v2_plan_report.json', 'hpatches_exclusion_review.json', 'hpatches_leakage_report.json', 'blink_vc_coordinate_audit.json', 'vsr_leakage_report.json', 'vsr_final_report.json', 'nights_leakage_report.json', 'nights_final_report.json']:
        rel = f'reports/{name}'
        if (ROOT / rel).is_file():
            add(rel)
        else:
            print(f'Optional provenance report not found: {rel}')
    total = sum((ROOT / p).stat().st_size for p in files)
    (ROOT / 'transfer_files_v2.txt').write_text('\n'.join(sorted(files)) + '\n', encoding='utf-8')
    report = dict(manifests=9, training_samples=train_count, evaluation_samples=eval_count, unique_training_images=len(train_images), unique_evaluation_images=len(eval_images), total_files=len(files), total_bytes=total, total_gb=round(total/1e9, 3))
    (ROOT / 'reports/transfer_v2_report.json').write_text(json.dumps(report, indent=2), encoding='utf-8')
    print(json.dumps(report, indent=2))
    print('TRANSFER INVENTORY PASSED. No data copied or uploaded.')

if __name__ == '__main__':
    main()
```


---

# Historical appendix — original 7 December handover (verbatim)

**Historical only:** the following original content includes obsolete V1 readiness statements and transfer instructions. Follow Sections 0–6 of the new update for the active workflow. The original material is preserved for provenance and reproducibility, not as current instructions.

# VLM task-transfer research — complete working-context handover

**Snapshot:** 7 December 2026 (Bangladesh time). **Cutoff:** the user's question, “how much time would i need to spend time to fine tune this on rented gpu approximately”, including the answer to that question. Later discussion about reducing sample counts, changing epochs, coresets, or choosing 3,000 samples is deliberately excluded. The active configuration at this snapshot is 4,000 samples per source task, three epochs and three seeds (proposed, not yet trained).

## 0. Instructions for a future ChatGPT conversation

Read this whole file before suggesting the next step. Treat it as a project handover, not as proof that unperformed experiments happened. Continue from the last confirmed milestone, do not restart data collection or ask for already supplied information. Work step by step, supply executable Python scripts and Git Bash commands, tell the user where to save each script, and ask them to show terminal output before progressing. Use English. The user works in VS Code on Windows; all dataset preparation is CPU-side on D:, with GPU rental intended only for actual model work. Preserve the original manifests, images and reports. Do not introduce older thesis experiments outside this conversation. Do not claim exact paper reproduction: this is a reduced-scale reconstruction.

**Last confirmed milestone:** `export_training_data.py` and `export_evaluation_data.py` both completed successfully. The transfer-list script was supplied, but execution has not been confirmed. Baseline evaluator, training loader, LoRA trainer and PGF analysis scripts have not been completed/tested on the user's machine. HPatches is structurally valid but remains provisional pending shortcut and manual quality review. No model baseline, fine-tuning, transfer measurement, prediction or mitigation result exists yet.

### Evidence and source limits

- This handover combines the conversation record, the earlier generated 20-page report (`VLM_Thesis_Dataset_Preparation_Report.pdf`), the reference paper (`Understanding Task Transfer in Vision-Language Models — CVPR 2026.pdf`), available generated Python files and screenshots. It is not a verbatim transcript.
- Local project files on the user's Windows machine have not been uploaded. Values reported by the terminal are distinguished from plans and estimates. The four available exact Python script bodies are embedded in Appendix A. Two scripts supplied in chat are reproduced in Appendix B. Earlier local script bodies are not all available; their names, commands, algorithms and output paths are documented instead. No raw dataset or model weights are embedded.
- Prior report inferred NIGHTS finalization; the later successful integration script confirms its final manifest passed structural, label, vote, image-order and decode checks. Separate earlier visual preview/validator output remains unverified.

## 1. Thesis objective and reference paper

Final-year undergraduate thesis (North South University, Bangladesh; CSE/EEE499). Broad topic: prediction and mitigation of negative transfer during vision-language model fine-tuning. Immediate goal is to establish a reproducible empirical transfer matrix before attempting prediction/mitigation. The immediate experiment uses three source tasks and six evaluation tasks.

Reference: Sachdeva, Uppal, Java and Balasubramanian, *Understanding Task Transfer in Vision-Language Models*, CVPR 2026, arXiv:2511.18787 (v2 April 9, 2026). See Section 4, Table 2, Figure A.11, Appendix A.5, Table A.4. https://arxiv.org/abs/2511.18787

The authors independently fine-tune Qwen2.5-VL 3B, 7B and 32B models on 13 perception tasks, evaluate across BLINK validation tasks, and characterize positive and negative transfer. Four random seeds, eight A100 40GB GPUs, LoRA r=8, alpha=16, batch size 16, learning rate 1e-4, weight decay 0, warmup 0.03, cosine scheduler and mixed precision were reported. Official BLINK evaluation code and GPT-4.1 answer extraction were used. The original training data came from underlying datasets reformatted to task definitions, because BLINK provides validation/test rather than training splits. Exact author preprocessing code/records were not located. The authors' durations differ by task.

### Paper source inventory (Table A.4, not our training set)

| Task | Underlying source | Reported training examples | Duration |
|---|---|---:|---|
| Counting | TallyQA | 250,000 | 1 epoch |
| Relative Depth | Depth in the Wild + annotations | 210,000 | 1 epoch |
| Art Style | WikiArt | 100,000 | 1,000 steps |
| Functional Correspondence | FunKPoint | 100,000 | 2,000 steps |
| Forensic Detection | COCO / SDXL / web | 60,518 | 100 steps |
| Semantic Correspondence | SPair-71k | 36,000 | 5 epochs |
| Object Localization | LVIS | 18,912 | 1,480 steps |
| Visual Similarity | DreamSim NIGHTS | 15,914 | 2,500 steps |
| Relative Reflectance | Intrinsic Images in the Wild | 14,000 | 10 epochs |
| Jigsaw | TARA | 11,837 | 920 steps |
| Spatial Relation | VSR | 7,000 | 5 epochs |
| Visual Correspondence | HPatches | 6,000 | 10 epochs |
| Multi-view Reasoning | Wild 6D | 4,000 | 10 epochs |

The earlier generic `blink_data_preparation.zip` / `prepare.py` prototype covered Counting, Spatial Relation and Visual Similarity; it was superseded by the final choice below. Do not use Counting as an active source or evaluation task. Forensic Detection was considered for training but retained only for evaluation due to preparation complexity.

## 2. Frozen experiment design at cutoff

| Task | Abbrev. | Perceptual level | Train | Evaluate | Training source |
|---|---|---|---|---|---|
| Visual Correspondence | VC | Low | Yes | Yes | HPatches |
| Spatial Relation | SR | Mid | Yes | Yes | Visual Spatial Reasoning (VSR) |
| Visual Similarity | VS | High | Yes | Yes | DreamSim NIGHTS |
| Relative Depth | RD | Low | No | Yes | BLINK val only |
| Art Style | AS | Mid | No | Yes | BLINK val only |
| Forensic Detection | FD | High | No | Yes | BLINK val only |

Original paper's actual 3B PGF submatrix, Figure A.11 (NOT our results):

| Source / target | VC | SR | VS | RD | AS | FD |
|---|---:|---:|---:|---:|---:|---:|
| VC | +0.54 | -0.17 | -0.19 | +0.17 | -0.11 | -0.14 |
| SR | +0.03 | +0.20 | -0.10 | +0.34 | -0.14 | -0.17 |
| VS | +0.07 | -0.12 | +0.69 | +0.36 | +0.13 | -0.05 |

There are 9 negative and 6 positive off-diagonal relationships; 3 positive self-task cells. This is a targeted selection informed by previous results, not an unbiased survey of all tasks. Negative transfer is not guaranteed in our reduced-data setting.

**PGF = Perfection Gap Factor**, paper equation (3): `PGF(i→j) = (Acc(after training on i, j) - Acc(base, j)) / (U_j - Acc(base, j) + epsilon)`, where epsilon = 1e-6, and U_j is the performance ceiling (usually 100%); use consistent accuracy scale, report it explicitly. Negative means degradation, positive means gain. Also report raw accuracy and percentage-point change. Extreme baseline values require care. Compute per seed then mean and variability. Do not report reference matrix as measured local results.

### Proposed model setup (not executed)

| Parameter | Value at cutoff |
|---|---|
| Base checkpoint | `Qwen/Qwen2.5-VL-3B-Instruct` (pin exact revision later) |
| Training sources | 3 independent tasks |
| Training records | 4,000 each; 12,000 total |
| Evaluation | 6 BLINK `val` configs, 823 questions total |
| Adaptation | LoRA; QLoRA only if necessary and report difference |
| LoRA rank / alpha | 8 / 16 |
| Learning rate | 1e-4 |
| Weight decay | 0 (paper setting; proposed) |
| Microbatch / gradient accumulation | 1 / 16 initially |
| Effective batch | 16 |
| Epochs | 3 |
| Seeds | 42, 123, 3407 (proposed) |
| Warmup ratio / scheduler | 0.03 / cosine |
| Precision | BF16 if supported |
| Memory options | gradient checkpointing, Flash Attention if supported |
| Metrics | accuracy, raw change, PGF |

Each independent run starts from the identical pretrained base (NOT successive fine-tuning or merging all tasks). Nine runs = 3 tasks × 3 seeds. Approx. 750 optimizer steps/run = 4000 × 3 / 16; 6,750 total optimizer steps, 108,000 sample presentations. 6 baseline task evaluations and 54 post-training task evaluations; 823 baseline predictions and 7,407 post-training predictions. Result matrix 3×6 with 18 cells and 15 off-diagonal transfers. Prediction and mitigation are later research phases, not yet designed or performed.

## 3. Local development environment and troubleshooting

- Windows, VS Code, Git Bash MINGW64. Project root `D:/dataset preparation` (Git Bash `/d/dataset preparation`). User terminal prompt `bilas@BILASH MINGW64 /d/dataset preparation`. Existing `.venv` active.
- Python 3.13.7 appeared in VS Code; `py -3.11 -m venv .venv` failed because 3.11 was not installed. Do not assume 3.11 is in use. Verify exact interpreter/package versions before cloud training. Windows/Git Bash activation: `source .venv/Scripts/activate` (not PowerShell syntax).
- Dependencies installed/recommended during prep: datasets, huggingface_hub, pandas, numpy, pillow, opencv-python, requests, tqdm, matplotlib, imagehash, remotezip. `pip freeze > requirements.txt` for provenance. Do not reuse Windows venv on Linux.
- C drive fell to 83.1 MB free, causing HF cache disk reconstruction error 112. D drive had 70.5 GB at one screenshot, 73.84 GB before full NIGHTS download. Current free space unknown. HF cache redirected/moved to D. OpenBLAS allocation failure fixed by thread limits; root cause not proven. Unauthenticated HF and Windows symlink warnings were nonfatal. Don't turn off TLS verification.

```bash
cd '/d/dataset preparation'
source .venv/Scripts/activate
python --version
export HF_HOME="D:/AI_cache/huggingface"
export HF_HUB_CACHE="$HF_HOME/hub"
export HF_DATASETS_CACHE="$HF_HOME/datasets"
export HF_XET_CACHE="$HF_HOME/xet"
export TMP="D:/AI_cache/temp" TEMP="D:/AI_cache/temp" TMPDIR="D:/AI_cache/temp"
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1
export MKL_NUM_THREADS=1 NUMEXPR_NUM_THREADS=1
df -h /c /d
```

All preprocessing scripts are invoked from the project root. Preserve relative POSIX-style image paths. Linux training scripts must use Linux-appropriate caches, not hardcoded D: paths.

## 4. Spatial Relation — VSR (completed and structurally validated)

Source: `cambridgeltl/vsr_random` official train annotations, https://huggingface.co/datasets/cambridgeltl/vsr_random. BLINK `Spatial_Relation` val and test each 143 questions; one image per question, binary answers. Random split is our reconstruction choice, not verified as paper's exact split.

### Annotation transformation

VSR original train annotations: 7,680. Converted valid candidates: 7,393 (3,742 A / 3,651 B). 287 skipped for unsupported grammatical conversions, invalid labels, duplicates, etc.; separate reason counts unavailable. Retain original caption, original label, COCO filename/link, relation and annotator/vote metadata. Regex handles subject `is`/`are` predicate and moves copula ahead of subject. Exact prompt example:

```text
Image: 000000296471.jpg
Caption: The cat is inside the refrigerator.
Original label: 0
Relation: inside
Question/prompt:
Is the cat inside the refrigerator?
Select from the following choices.
(A) yes
(B) no
Answer: (B)
```

Label 1 → `(A)` yes; label 0 → `(B)` no. Deduplicate using image/question key. 4,856 distinct COCO images among candidates: 4,649 train2017 and 207 val2017.

### Download

Initial original COCO HTTPS downloader failed 4,856/4,856 due to SSL hostname mismatch (curl confirmed). Switched to HF COCO-2017 mirror `srishti-kaushik/COCO-2017`, streaming configs `images_train2017`, `images_val2017`, each split `train`. Save original image bytes using exact COCO filenames, validate with Pillow, resume by skipping valid files. Test saved one 97,643-byte image; full run saved 4,855 more; zero missing. https://huggingface.co/datasets/srishti-kaushik/COCO-2017

### Leakage screening and finalization

Compare all 4,856 source images with all 1,895 image references of the six BLINK validation tasks. Decoded RGB SHA-256 (including dimensions), 64-bit pHash, Hamming threshold ≤4. Exclude entire source image and associated questions when potentially matching.

| Result | Count |
|---|---:|
| Potential near-duplicate images excluded | 68 |
| Associated questions removed | 137 |
| Remaining candidates | 7,256 |
| Remaining A / B | 3,672 / 3,584 |
| Final questions | 4,000 |
| Final A / B | 2,000 / 2,000 |

Finalizer checks raw caption conflicts, duplicate keys, missing files, uses proportional relation-stratified sampling within each label (seed 42). Validator checks image decoding, answer mapping, prompt, ID uniqueness. 100-sample balanced manual preview. User confirmed validation and manual inspection. Later training export passed. Estimated final distinct image count 3,081 by subtraction from overall image total, assuming NIGHTS and HPatches have their stated unique counts; verify from actual report.

```bash
python scripts/download_vsr.py
python scripts/inspect_vsr.py
python scripts/inspect_blink.py
python scripts/prepare_vsr.py
# download_vsr_images.py was the failed original COCO approach; don't repeat
python scripts/download_vsr_hf.py --test
python scripts/download_vsr_hf.py
python scripts/check_vsr_leakage.py
python scripts/finalize_vsr.py
python scripts/validate_vsr.py
python scripts/preview_vsr.py
```

Files: `raw/vsr/train.jsonl`, `raw/vsr/images/`, `prepared/spatial_relation_candidates.jsonl`, `prepared/spatial_relation_clean.jsonl`, `prepared/spatial_relation.jsonl`. Reports `reports/vsr_leakage_report.json`, `reports/vsr_final_report.json`, `reports/vsr_preview.html`.

## 5. Visual Similarity — DreamSim NIGHTS (completed; integration validated)

Sources: https://github.com/ssundaram21/dreamsim and https://data.csail.mit.edu/nights/nights.zip. Official ZIP 61,475,483,837 bytes (~61.48 GB). HTTP range requests confirmed 206 Partial Content. Avoid downloading entire archive. Use `RemoteZip(session=..., support_suffix_range=False, initial_buffer_size=16*1024*1024, timeout=(15,120))` for data.csv and selected files. Four workers with independent sessions, retries and resume; safeguard free disk space.

CSV: 20,019 rows: train 15,941, val 1,958, test 2,120. Columns id, left_vote, right_vote, votes, ref_path, left_path, right_path, split, is_imagenet, prompt. No missing values reported. Paper reports 15,914 examples; difference from raw train count not explained. Only official train rows, votes ≥6 and one-hot (left_vote,right_vote) in {(1,0),(0,1)}. **Preserve CSV order** `[ref_path,left_path,right_path]`. Do NOT infer candidate identity from `_0.png` or `_1.png` suffix, because left can end in `_1.png`. Left preferred → `(A)`, right preferred → `(B)`.

Exact BLINK prompt:

```text
Given three similar but different images, take the first image as reference. Can you tell which one of the latter two images is most similar to the first one?
Select from the following choices.
(A) the second image
(B) the third image
```

Question field: `Which image is most similar to the reference image?`. Image order reference, left, right. Candidate count 4,500 (2,250 per answer, seed 42); 500 reserve. Initial test one 768×768 triplet, then 10 triplet test and full download. Full selective extraction 13,500 PNGs / 4,500 complete triplets / zero missing, terminal runtime 1h 9m 42s (excluding initial test). Exact/pHash screening of all triplet images against six BLINK val tasks, threshold ≤4; zero exclusions detected. This is not proof of zero leakage. Final sample selection 2,000 per answer, seed42, 4,000 total, 12,000 image references. Validation checks triplet ordering, labels, votes, train split, unique records, readable images. HTML 100-triplet preview with green border on ground truth. User moved on after validation instructions; integration export subsequently checked all records successfully.

```bash
python scripts/inspect_blink_vs.py
python scripts/download_nights_annotations.py
python scripts/inspect_nights.py
python scripts/prepare_nights.py
python scripts/test_nights_download.py
python scripts/download_nights_images.py --limit 10 --workers 4
python scripts/download_nights_images.py --workers 4
python scripts/check_nights_leakage.py
python scripts/finalize_nights.py
python scripts/validate_nights.py
python scripts/preview_nights.py
```

Files: `raw/nights/data.csv`, `raw/nights/ref/`, `raw/nights/distort/`, `prepared/visual_similarity_clean.jsonl`, `prepared/visual_similarity.jsonl` (candidate manifest generated earlier, exact filename not established here). Reports `nights_preparation_report.json`, `nights_download_report.json`, `nights_leakage_report.json`, `nights_final_report.json`, `nights_preview.html` under `reports/`.

## 6. Visual Correspondence — HPatches (generated; quality issue unresolved)

Official source https://github.com/hpatches/hpatches-dataset; full image archive downloaded using `hf_hub_download(repo_id="vbalnt/hpatches",repo_type="dataset",filename="hpatches-sequences-release.zip",local_dir="raw/hpatches")`; archive ~1.3GB, extracted 116 sequences. Each has six PPM images `1.ppm` through `6.ppm` and homographies `H_1_2` ... `H_1_6`; i_ prefix illumination, v_ viewpoint. BLINK `Visual_Correspondence` val 172 questions, two images, height1024, red circle radius about 10px, REF on reference, A–D on target. Five examples exported to `reports/blink_vc_examples`.

### Scene-level leakage screening

- Indexed 696 original images. Exact SHA/pHash against all six BLINK val tasks. Additional SIFT+FLANN+RANSAC matching specifically against VC val. Screening SIFT 800 features, longest side ≤1024px, FLANN shortlist12, ratio 0.75, RANSAC threshold4px, ≥8 inliers and ratio≥0.35 for exclusion. Exclude whole sequence if any matching image.
- 116 original sequences, 95 excluded, 21 retained (12 illumination, 9 viewpoint), zero unresolved VC evaluation images (meaning each had candidate matches, not proven true positives). Conservative thresholds may remove non-overlapping scenes. No relaxation solely to obtain more records. Retained scenes contain just 126 original photos and ≤105 original reference-to-target pairs; 4,000 generated questions are not 4,000 independent scenes.
- `reports/hpatches_leakage_report.json`, `prepared/hpatches_allowed_sequences.json`.

Retained scenes:

```text
i_castle i_dc i_fruits i_kurhaus i_leuven i_lionnight
i_londonbridge i_pencils i_pool i_school i_smurf i_zion
v_adam v_bip v_bricks v_busstop v_courses v_dirtywall
v_pomegranate v_samples v_woman
```

### Geometric question creation

Resize both images to height1024 preserving aspect ratio. Use pixel-center-corrected resize matrices S_ref and S_target. `H_resized = S_target @ H_original @ inv(S_ref)`. Project homogeneous reference point `p=(x,y,1)`, `q=H_resized @ p`, divide by last coordinate. SIFT nfeatures2500, up to700 retained spatially thinned points. Require 80px image margin; reference point spacing ≥12px within original pair. Distractors from other projected keypoints, each 80–650px from correct point and ≥80px apart; shortlist up to60. Correct label randomized subject to balance. Mark red circles radius10, stroke2, red label with white outline. Lossless PNG compression3. Seed42. Preserve geometric metadata and paths for audit.

Exact BLINK-style prompt:

```text
A point is circled on the first image, labeled with REF. We change the camera position or lighting and shoot the second image. You are given multiple red-circled points on the second image, choices of "A, B, C, D" are drawn beside each circle. Which point on the second image corresponds to the point in the first image? Select from the following options.
(A) Point A
(B) Point B
(C) Point C
(D) Point D
```

Question field `Which point is corresponding to the reference point?`. Manifest metadata: idx, task, sequence, source_paths, images, question, choices, answer, prompt, reference_point_xy, correct_target_xy, candidate_points_xy, resized_homography, homography_file, image_height, seed, coordinate_shortcut_correct. Keep `prepared/` metadata because later standardized training manifest drops it.

### Pilot and full generation

Pilot 4 questions/scene, 84 total, 168 images, A/B/C/D = 21 each; no failures; storage286.66MB; projected full size13.65GB. Two user-submitted examples (basket with flower, building facade) visually appeared correct, labels D and A respectively; both lighting cases. This is not exhaustive validation.

Full script imports `prepare_hpatches_pilot.py` (keep both in `scripts/`). Plan-only mode generates 4,000 geometry records, balanced scene quotas188/192 (multiples of4), cycles j=2..6; distinct reference positions per pair; fallback across pairs. Existing plan reused with hash and shape checks for resume. `--samples` default4000, divisible4. Plan file `prepared/visual_correspondence_plan.jsonl`, report `reports/hpatches_plan_report.json`. Full render requires adequate disk, recommended ~25GB free (conservative estimate+reserve), stops when reserve insufficient. Full final manifest `prepared/visual_correspondence.jsonl`, images `prepared/vc_images/`, final report `reports/hpatches_final_report.json`, HTML `reports/hpatches_final_preview.html` with100 balanced random examples. Exact scripts in Appendix A. Synthetic full test passed on small fixtures; actual full local generation later completed.

```bash
python scripts/download_hpatches.py
python scripts/inspect_blink_vc.py
python scripts/check_hpatches_leakage.py
python scripts/prepare_hpatches_pilot.py
python scripts/prepare_hpatches_full.py --plan-only
python scripts/prepare_hpatches_full.py
```

### Actual full generation output and unresolved coordinate shortcut

Screenshot `image(20261206-183811).webp` shows FINAL GENERATION COMPLETE — manual review required; 8,000 annotated images, 13.654 GB, seed42, min candidate separation80px. 4,000 samples, 1,000 per answer confirmed by later export.

| Subset | Scenes | Samples | Coordinate-only accuracy |
|---|---:|---:|---:|
| Illumination | 12 | 2,292 (derived) | 99.48% |
| Viewpoint | 9 | 1,708 | 45.96% |
| Overall | 21 | 4,000 | 76.62% |
| Random guess | — | — | 25% |

Shortcut predicts nearest target candidate by Euclidean distance in normalized image coordinates, without appearance. This is NOT model accuracy. Fixed-viewpoint illumination pairs make matching positions easy; risk that model learns coordinate rather than true visual correspondence. Limited scene diversity is a separate limitation. Do not claim all data are research-quality merely because export passed.

A separate `audit_blink_vc_shortcut.py` provided: random40 official BLINK VC val examples, seed42; click REF center then A,B,C,D centers, score nearest normalized coordinate, skip unreadable examples, answer/score hidden until finish, save JSON. Run:

```bash
python scripts/audit_blink_vc_shortcut.py
explorer.exe reports/blink_vc_shortcut_audit
# open audit.html in browser
```

Audit was NOT confirmed complete. Use as descriptive check only, not repeatedly tune training on final BLINK labels. If changing training protocol based on evaluation observations, disclose and reserve independent final evaluation data. Prefer training-only criteria/separate dev set. Keep existing generated images unchanged pending decision. No evidence that coordinate-only issue has been resolved. Leakage screening targeted only six val configs, not test; perceptual matching has false positive and false negative risks. No guarantee of zero leakage or unknown pretraining overlap.

## 7. Training manifest integration — SUCCESS

Exact `export_training_data.py` is embedded in Appendix A. User ran `python scripts/export_training_data.py` and supplied screenshot `image(20261206-192449).webp` confirming `EXPORT PASSED. Manifests saved to training/. HPatches remains provisional; this is not a fine-tuning run.`

The script validates 4,000 records/task, expected task and choices, unique IDs and image/question keys, image counts and project containment, decodes each unique image, checks prompt choice strings, exact label distribution, VSR original label mapping, NIGHTS vote thresholds/train split/source path order, and writes portable Qwen-style messages with images first and then prompt, assistant content only answer. It reuses images without copying. It does not verify all HPatches homography geometry itself, or prove suitability of image resolution. Output replacement is atomic per manifest. Source metadata retained in originals, not standardized training output.

```text
training/spatial_relation.jsonl
training/visual_similarity.jsonl
training/visual_correspondence.jsonl
reports/training_export_report.json
```

Example standardized record (illustrative ID):

```json
{"idx":"train_SR_00001","task":"Spatial_Relation","messages":[{"role":"user","content":[{"type":"image","image":"raw/vsr/images/000000296471.jpg"},{"type":"text","text":"Is the cat inside the refrigerator?\nSelect from the following choices.\n(A) yes\n(B) no"}]},{"role":"assistant","content":[{"type":"text","text":"(B)"}]}]}
```

Actual report screenshot:

```json
{"total":{"samples":12000,"unique_images":23081,"image_storage_gb":26.426}}
```

VC report visible: image_storage_gb 13.654, source_sha256 `40b87c86df2cb531f0e28bc7461ba017e1088bf38ddf441f540ca046588f11da`, quality_status `provisional_pending_shortcut_review`, scenes21. VSR and NIGHTS combined image storage12.772GB, individual sizes not visible; consult actual JSON. Total image references24,000 (4,000 SR +12,000 VS+8,000 VC), unique paths23,081. These are path counts, not unique visual content. Trainer still requires implementation and smoke testing with actual Qwen processor, assistant-only loss masking, consistent image processing, correct labels and no ground-truth leakage.

## 8. Evaluation manifest export — SUCCESS

User ran `python scripts/export_evaluation_data.py` and supplied screenshot `image(20261206-193255).webp`. Six exact Hugging Face configurations from `BLINK-Benchmark/BLINK`, split `val`:

```text
Spatial_Relation
Visual_Similarity
Visual_Correspondence
Relative_Depth
Art_Style
Forensic_Detection
```

Source https://huggingface.co/datasets/BLINK-Benchmark/BLINK. Script in Appendix B. Loads cached dataset, preserves `idx`, original question/prompt/choices/answer, image order `image_1` to `image_4` skipping nulls, exports RGB PNGs to `evaluation/<task>/images/<idx>_<i>.png`, creates per-task `data.jsonl`. User messages only; answer kept in separate field for scoring, never part of model input. Report per-task counts, image refs, answer distribution, manifest SHA-256, dataset fingerprint. Actual totals:

```json
{"total_samples":823,"total_image_references":1895,"storage_gb":2.271}
```

Screenshot also shows final Forensic_Detection manifest `evaluation/Forensic_Detection/data.jsonl`, fingerprint `71533ed4026352fc`, manifest SHA-256 `1729afb5d6be4957dfd5831ea7a7c1aa493ea4aadcda31218458e148c907d6f` (verify exact SHA from report rather than screenshot transcription). Full per-task counts not visible in screenshot; SR143 and VC172 known from earlier inspection. Do not invent remaining counts. Report saved `reports/evaluation_export_report.json`. Same 823 questions to be used for baseline and all adapters. Evaluation script has not yet been implemented. Keep answer extraction/decoding fixed across runs; if using deterministic letter parsing instead of paper's GPT-4.1 judge, explicitly document the methodological difference, invalid-answer handling and any parser limitations. Pin exact model/data revisions, processor settings and dependencies for reproducibility.

## 9. Current file layout and exact data transfer requirements

```text
D:/dataset preparation/
  .venv/                  # local only
  raw/
    vsr/train.jsonl
    vsr/images/           # upload referenced images only
    nights/data.csv
    nights/ref/           # upload referenced files only
    nights/distort/       # upload referenced files only
    hpatches/             # local original PPMs/homographies/ZIP
  prepared/
    spatial_relation_candidates.jsonl
    spatial_relation_clean.jsonl
    spatial_relation.jsonl
    visual_similarity_clean.jsonl
    visual_similarity.jsonl
    hpatches_allowed_sequences.json
    visual_correspondence_plan.jsonl
    visual_correspondence.jsonl
    vc_images/            # final annotated PNGs (upload referenced only)
  training/
    spatial_relation.jsonl
    visual_similarity.jsonl
    visual_correspondence.jsonl
  evaluation/
    Spatial_Relation/{data.jsonl,images/}
    Visual_Similarity/{data.jsonl,images/}
    Visual_Correspondence/{data.jsonl,images/}
    Relative_Depth/{data.jsonl,images/}
    Art_Style/{data.jsonl,images/}
    Forensic_Detection/{data.jsonl,images/}
  scripts/                # local preprocessing; future runtime scripts
  reports/                # JSON reports and HTML previews
  notebooks/              # optional analysis
  requirements.txt        # suggested; existence not confirmed
  transfer_files.txt      # proposed; execution not confirmed
```

Upload `training/*.jsonl`, exactly their referenced images, all six evaluation manifests and referenced images, reproducibility JSON reports, and final runtime scripts once developed. Preserve paths as above under server project root `~/vlm_project`. Do not upload entire project, raw archive, original HPatches PPMs, unused VSR/NIGHTS images, candidate/pilot files, .venv or HF cache. Keep raw data locally for provenance. Prepared originals may be optionally uploaded for analysis but not needed by basic training loader. Download Qwen weights directly on remote machine.

| Size item | Decimal GB |
|---|---:|
| VSR + NIGHTS selected images | 12.772 |
| HPatches selected annotated PNGs | 13.654 |
| All selected training images | 26.426 |
| BLINK exported evaluation folder | 2.271 |
| Approximate combined dataset | 28.697 (~29GB) |

Training:12,000 records; evaluation:823; combined12,823. 23,081 distinct training image paths and 1,895 evaluation image references. Combined storage is approximate because training JSONLs/reports/scripts excluded from image size and evaluation folder measurement may include other files. Exact transfer total to be calculated from manifest paths.

### Transfer list (provided; not confirmed run)

Save Appendix B `create_transfer_list.py` under `scripts/`. Run `python scripts/create_transfer_list.py`. Reads both training and evaluation manifests, extracts image paths from messages, ensures relative paths exist, deduplicates file list and adds JSON reports. Prints manifest count (expect9), file count, actual bytes/1e9, writes `transfer_files.txt`. Does not duplicate images or create a large archive. Runtime scripts and transfer list itself need to be transferred separately or added to inventory once ready. Before actual transfer verify manifest hashes and no missing files. Script rejects absolute paths but is not hardened against arbitrary untrusted path traversal; only use with own manifests.

### Remote transfer options

Recommend SSH directly to rented GPU server; no intermediate Google Drive upload required. Obtain provider host, port, username and key. Example Git Bash streaming tar (no extra local 29GB archive):

```bash
set -o pipefail
tar -cf - -T transfer_files.txt | ssh -p PORT USER@HOST "mkdir -p ~/vlm_project && tar -xf - -C ~/vlm_project"
```

Replace placeholders; actual server connection not chosen yet. This is not resumable if interrupted. Prefer rsync via WSL on Windows for unstable internet, if server supports it, e.g. after converting local drive path to `/mnt/d/dataset preparation/`:

```bash
# Example only; run in WSL from project root, not Git Bash unless rsync installed.
rsync -av --partial --files-from=transfer_files.txt -e 'ssh -p PORT' ./ USER@HOST:~/vlm_project/
```

Ensure remote destination exists and actual path is on persistent storage. Check remote hashes/manifest references before training. Keep final adapters, metrics and logs backed up before destroying instance. Upload time in ideal seconds = bytes×8 / link speed(bits/sec). At 50 Mbps 28.697GB takes ~76.5 minutes (1.28 hours) ideally; prior planning estimate 1.3–2h with overhead. At 10 Mbps ~6.38h, at 100Mbps ~38.3min. Actual speed not measured.

## 10. GPU rental setup and estimated training time (cutoff question)

User asked: “how much time would i need to spend time to fine tune this on rented gpu approximately”. Answer at snapshot: approximately **15–30 GPU hours for nine full fine-tuning runs on a single RTX 4090**, assuming efficient LoRA and controlled image resolution; **20–40 rental hours** initial all-in budget including upload, setup, baseline and evaluation. Estimates only; no pilot throughput measured. This is not a guarantee.

Hardware recommended: Vast.ai or similar provider, RTX4090 24GB or RTX5090 32GB, RAM32–64GB, Ubuntu, SSH, compatible CUDA/PyTorch; server disk100–120GB (120GB preferred). Standard BF16 LoRA if fits, gradient checkpointing and Flash Attention if supported; QLoRA fallback changes experimental protocol. Avoid nine complete model copies, reuse base and save nine separate LoRA adapters. Proposed storage budget for 100GB: data29, base weights8, Python/CUDA12, adapters/checkpoints15, temporary/cache10, free reserve26 GB. These are planning estimates, not measured actual storage. Check available disk/VRAM after setup.

| Task | Images/sample | Approx. per-seed full run |
|---|---:|---:|
| VSR Spatial Relation | 1 | 1–2h |
| NIGHTS Visual Similarity | 3 | 2–4h |
| HPatches Visual Correspondence | 2 higher resolution | 2–4h |
| All three tasks one seed | — | 5–10h |
| All nine runs, 3 seeds | — | 15–30h |

Approximate underlying throughputs 0.8–3.3 samples/sec depending task. Images and visual token counts, batch size, activation checkpointing, attention implementation, image decode and storage speed affect throughput. Cap/inspect visual resolution to avoid excessive VRAM and preserve readable VC annotations. At this cutoff no final pixel/token cap has been selected. No measured GPU time or price exists yet.

| Stage | Earlier planning range |
|---|---:|
| Upload ~28.7GB at 50Mbps | 1.3–2h |
| Setup/model download | 30–60min |
| Baseline 823 predictions | 15–45min |
| Pilot/debug | 30–60min |
| Full 9 training runs | 15–30h |
| Post-training 7,407 predictions | 2–5h |
| PGF export | 5–15min |
| Approx. total | 20–40h |

For arbitrary throughput `s` in sample presentations per second, full training hours `= (4000 * 3 tasks * 3 epochs * 3 seeds)/(s*3600) = 30/s`. One seed all three tasks `= 10/s`. At 1.5 samples/s: 20h all nine; 6.67h one seed; at 1.0:30h; at 0.5:60h (slower than original budget). A 50-step pilot at effective batch16 consumes about800 sample presentations per source. Three such pilots at 1.5 samples/s alone take ~26.7min of training, plus setup. Measure per-task throughput after warmup and estimate separately; pilot VRAM and image preprocessing especially important. Earlier calculator used five extra hours as a simplified overhead assumption; not a bound. Illustrative $0.40/hour (not verified market price) × 25h = $10, excluding storage/network fees. Actual price must be checked at rental time.

Suggested staged run: first 50 optimizer steps per source as smoke/pilot, then 3 full independent runs for one seed, evaluate, and complete remaining six runs using planned seeds. Initial rental estimate 8–15h for pilot + first three runs and associated overhead. To avoid biased conclusions do not stop or change the protocol based only on whether desired negative transfer appears on final benchmark; use independent development criteria and report all planned runs. Later prediction/mitigation experiments not included in this rental estimate.

## 11. Resume checklist (what to do next)

- [x] Original paper inspected; selected 3 sources and 6 targets.
- [x] Download and preprocess VSR, NIGHTS, HPatches; screen overlap against six BLINK val configs.
- [x] Generate 12,000 records and final training format; export validated.
- [x] Export six BLINK eval configs, 823 records; report saved.
- [ ] Run `create_transfer_list.py`; verify actual transfer file count, bytes and integrity. No execution evidence yet.
- [ ] Complete HPatches final preview and coordinate audit; document limited scenes and possible shortcut. Keep provisional status until reviewed.
- [ ] Verify local reports and pin dataset/model versions; capture package versions. Review independent development split for tuning (none yet made).
- [ ] Implement baseline evaluator (Qwen loader, image ordering, generation, deterministic answer extraction, per-record predictions, per-task accuracy, invalid outputs, resume/checkpoints, no target answer in input). Use same evaluator before/after; exact script not yet supplied.
- [ ] Implement LoRA trainer: assistant-only loss, verify prompt masking and image token positions, independent base initialization, reproducible seeds, checkpoint retention, memory controls, Qwen processor smoke test. Do not change hyperparameters silently.
- [ ] Implement PGF/accuracy matrix calculation and plots, with seed-specific outputs and uncertainty. Decide on extraction protocol and disclose paper differences.
- [ ] Finalize runtime scripts + requirements for Linux, create exact upload manifest/checksums, then rent GPU.
- [ ] Transfer selected files, verify remote, download base model, measure pilot throughput and memory.
- [ ] Run baseline and 9 planned independent trainings, then post-training evaluations.
- [ ] Analyze negative transfer, subsequently design prediction and mitigation experiments.

**Recommended immediate response if this file is uploaded into a fresh chat:** acknowledge the completed exports, check whether transfer list or HPatches audit has been run since this snapshot, and continue with the baseline evaluator / data integrity preparation, not dataset recollection. Do not rent prematurely. Do not assume later changes to sample counts.

## 12. Source and artifact registry

- Reference paper: `Understanding Task Transfer in Vision-Language Models — CVPR 2026.pdf` (supplied).
- Earlier progress report: `VLM_Thesis_Dataset_Preparation_Report.pdf` (20 pages, generated before final training and eval exports; includes earlier screenshots and three embedded scripts).
- Screenshots: `image(20261206-183811).webp` full HPatches, `image(20261206-192449).webp` training export, `image(20261206-193255).webp` evaluation export. Earlier screenshots and intermediate stats are also in report. Screenshots not embedded in this text-only handover.
- VSR: https://huggingface.co/datasets/cambridgeltl/vsr_random ; COCO mirror https://huggingface.co/datasets/srishti-kaushik/COCO-2017
- NIGHTS: https://github.com/ssundaram21/dreamsim ; https://data.csail.mit.edu/nights/nights.zip
- HPatches: https://github.com/hpatches/hpatches-dataset ; https://huggingface.co/datasets/vbalnt/hpatches
- BLINK: https://huggingface.co/datasets/BLINK-Benchmark/BLINK
- Qwen base: https://huggingface.co/Qwen/Qwen2.5-VL-3B-Instruct

## Appendix A. Exact available Python source files

These source bodies are copied from the actual available generated files, not invented reconstructions. Save individually into `scripts/` if necessary; prefer the user's actual local versions if modified. Four scripts are included. The preceding workflow is the authoritative state summary.

### `prepare_hpatches_pilot.py`

SHA-256: `d0e8fe2660edb980e01bc56812e24603e792c812d773d6f3fa507fb84b73ddab`

```python
"""Generate four BLINK-style VC pilot questions per allowed HPatches scene.
Run from the dataset preparation project root. Existing source files are not changed.
"""
import os
os.environ['OPENBLAS_NUM_THREADS'] = '1'
os.environ['OMP_NUM_THREADS'] = '1'
import cv2
import numpy as np
import random
import json
import html
from pathlib import Path
from collections import Counter
from tqdm import tqdm

ROOT = Path('raw/hpatches')
ALLOWED = Path('prepared/hpatches_allowed_sequences.json')
OUT = Path('prepared/vc_pilot_images')
MANIFEST = Path('prepared/visual_correspondence_pilot.jsonl')
REPORT = Path('reports/hpatches_pilot_report.json')
PREVIEW = Path('reports/hpatches_pilot_preview.html')
SEED = 42
HEIGHT = 1024
MARGIN = 80
SEPARATION = 80
LETTERS = 'ABCD'
PROMPT = (
    'A point is circled on the first image, labeled with REF. '
    'We change the camera position or lighting and shoot the second image. '
    'You are given multiple red-circled points on the second image, '
    'choices of "A, B, C, D" are drawn beside each circle. '
    'Which point on the second image corresponds to the point in the first image? '
    'Select from the following options.\n'
    '(A) Point A\n(B) Point B\n(C) Point C\n(D) Point D'
)

cv2.setNumThreads(2)
cv2.setRNGSeed(SEED)
rng = random.Random(SEED)
sift = cv2.SIFT_create(nfeatures=2500)


def resized(path):
    image = cv2.imread(str(path), cv2.IMREAD_COLOR)
    if image is None:
        raise ValueError(f'Cannot read {path}')
    h, w = image.shape[:2]
    nw = round(w * HEIGHT / h)
    sx, sy = nw / w, HEIGHT / h
    # OpenCV resize uses pixel-center coordinates.
    S = np.array([[sx, 0, (sx-1)/2], [0, sy, (sy-1)/2], [0, 0, 1]], dtype=np.float64)
    return cv2.resize(image, (nw, HEIGHT), interpolation=cv2.INTER_AREA if h > HEIGHT else cv2.INTER_LINEAR), S


def inside(p, shape):
    h, w = shape[:2]
    return np.isfinite(p).all() and MARGIN <= p[0] < w-MARGIN and MARGIN <= p[1] < h-MARGIN


def dist(a, b):
    return float(np.linalg.norm(np.asarray(a)-np.asarray(b)))


def mark(img, point, label):
    x, y = map(int, np.rint(point))
    cv2.circle(img, (x,y), 10, (0,0,255), 2, cv2.LINE_AA)
    pos = (x+15, y-12)
    cv2.putText(img, label, pos, cv2.FONT_HERSHEY_SIMPLEX, .75, (255,255,255), 4, cv2.LINE_AA)
    cv2.putText(img, label, pos, cv2.FONT_HERSHEY_SIMPLEX, .75, (0,0,255), 2, cv2.LINE_AA)


def get_points(ref):
    gray = cv2.cvtColor(ref, cv2.COLOR_BGR2GRAY)
    kps = sift.detect(gray, None)
    pts = []
    # Spatial thinning reduces repeated detections of the same corner.
    for kp in sorted(kps, key=lambda k: (-k.response, k.pt[0], k.pt[1])):
        p = np.array(kp.pt, dtype=np.float64)
        if inside(p, ref.shape) and all(dist(p,q) >= 12 for q in pts):
            pts.append(p)
        if len(pts) >= 700:
            break
    return pts


def pair_pool(seq, ref, S1, points, j):
    target, Sj = resized(seq / f'{j}.ppm')
    H = np.loadtxt(seq / f'H_1_{j}', dtype=np.float64)
    if H.shape != (3,3) or not np.isfinite(H).all():
        raise ValueError(f'Invalid homography: {seq}/H_1_{j}')
    Hs = Sj @ H @ np.linalg.inv(S1)
    pairs = []
    for p in points:
        q = Hs @ np.array([p[0],p[1],1.0])
        if abs(q[2]) < 1e-9:
            continue
        q = q[:2]/q[2]
        if inside(q, target.shape):
            pairs.append((p,q))
    return target, Hs, pairs


def choose_points(pairs, used):
    order = list(range(len(pairs)))
    rng.shuffle(order)
    for idx in order:
        p, q = pairs[idx]
        if any(dist(p, old) < 24 for old in used):
            continue
        # Distractors are also projected scene points, not random blank pixels.
        pool = [r for k, (_,r) in enumerate(pairs)
                if k != idx and SEPARATION <= dist(q,r) <= 650]
        pool.sort(key=lambda r: dist(q,r))
        pool = pool[:60]
        rng.shuffle(pool)
        selected = []
        for r in pool:
            if all(dist(r,s) >= SEPARATION for s in selected):
                selected.append(r)
                if len(selected) == 3:
                    return p,q,selected
    return None


def save_image(path, img):
    path.parent.mkdir(parents=True, exist_ok=True)
    if not cv2.imwrite(str(path), img, [cv2.IMWRITE_PNG_COMPRESSION, 3]):
        raise IOError(f'Cannot write {path}')
    check = cv2.imread(str(path))
    if check is None or check.shape != img.shape:
        raise IOError(f'Failed image validation: {path}')


def main():
    seqs = sorted(Path(p) for p in json.loads(ALLOWED.read_text(encoding='utf-8')))
    if not seqs or len({s.name for s in seqs}) != len(seqs):
        raise ValueError('Empty or duplicate allowed sequence list')
    OUT.mkdir(parents=True, exist_ok=True)
    REPORT.parent.mkdir(parents=True, exist_ok=True)
    records, failures = [], []
    for seq in tqdm(seqs, desc='Generating pilot scenes'):
        ref, S1 = resized(seq/'1.ppm')
        points = get_points(ref)
        js = list(range(2,7))
        rng.shuffle(js)
        labels = list(LETTERS)
        rng.shuffle(labels)
        used = []
        for n,label in enumerate(labels):
            result = None
            for j in js[n:]+js[:n]:
                target,Hs,pairs = pair_pool(seq,ref,S1,points,j)
                result = choose_points(pairs,used)
                if result is not None:
                    break
            if result is None:
                failures.append({'sequence':seq.name,'answer':label,'reason':'No suitable points'})
                continue
            p,q,wrong = result
            used.append(p)
            candidates = list(wrong)
            candidates.insert(LETTERS.index(label),q)
            assert all(dist(a,b) >= SEPARATION for i,a in enumerate(candidates) for b in candidates[i+1:])
            projected = Hs @ np.array([*p,1.0])
            assert dist(projected[:2]/projected[2],q) < 1e-6
            image1,image2 = ref.copy(),target.copy()
            mark(image1,p,'REF')
            for name,point in zip(LETTERS,candidates):
                mark(image2,point,name)
            idx = f'pilot_VC_{seq.name}_{label}'
            paths = [OUT/f'{idx}_ref.png',OUT/f'{idx}_target.png']
            save_image(paths[0],image1)
            save_image(paths[1],image2)
            records.append({
                'idx':idx,'task':'Visual_Correspondence',
                'sequence':seq.name,'source_paths':[(seq/'1.ppm').as_posix(),(seq/f'{j}.ppm').as_posix()],
                'images':[p.as_posix() for p in paths],
                'question':'Which point is corresponding to the reference point?',
                'choices':[f'Point {x}' for x in LETTERS], 'answer':f'({label})','prompt':PROMPT,
                'reference_point_xy':p.tolist(),
                'correct_target_xy':q.tolist(),
                'candidate_points_xy':{x:r.tolist() for x,r in zip(LETTERS,candidates)},
                'resized_homography':Hs.tolist(),
                'homography_file':(seq/f'H_1_{j}').as_posix(),
                'image_height':HEIGHT,'seed':SEED
            })
    MANIFEST.write_text(''.join(json.dumps(r)+'\n' for r in records),encoding='utf-8')
    sizes = sum(Path(p).stat().st_size for r in records for p in r['images'])
    report = {'allowed_sequences':len(seqs),'represented_sequences':len({r['sequence'] for r in records}),
              'expected_samples':4*len(seqs),'generated_samples':len(records),
              'answer_distribution':dict(Counter(r['answer'] for r in records)),
              'scene_distribution':dict(Counter(r['sequence'] for r in records)),
              'storage_mb':round(sizes/1e6,2),
              'estimated_4000_samples_gb':round(sizes/max(1,len(records))*4000/1e9,2),
              'failures':failures,'seed':SEED,'min_candidate_separation_px':SEPARATION}
    REPORT.write_text(json.dumps(report,indent=2),encoding='utf-8')
    cards=[]
    for r in records:
        imgs=''.join(f'<img src="{html.escape(Path(p).resolve().as_uri(),quote=True)}" loading="lazy">' for p in r['images'])
        cards.append(f'<section><h3>{html.escape(r["idx"])}</h3><div>{imgs}</div><p>Answer: <b>{r["answer"]}</b></p></section>')
    PREVIEW.write_text('<!doctype html><meta charset="utf-8"><title>HPatches pilot</title><style>body{font-family:Arial;margin:24px;background:#f1f2f3}section{background:white;padding:16px;margin:16px 0}section div{display:grid;grid-template-columns:1fr 1fr;gap:12px}img{width:100%;height:auto}</style><h1>HPatches pilot — reference / target</h1>'+''.join(cards),encoding='utf-8')
    print(json.dumps(report,indent=2))
    print('Manifest:',MANIFEST,'\nPreview:',PREVIEW)
    if failures:
        raise SystemExit('Some scenes did not meet the pilot target. Review the report before scaling.')
    print('PILOT GENERATION COMPLETE — manual review still required.')

if __name__ == '__main__':
    main()
```

### `prepare_hpatches_full.py`

SHA-256: `2a4306e1166203de8c99970ff7ed7a9b71bb6b36ad0335df7b0728c7d560cfc9`

```python
"""Scale the reviewed HPatches pilot to a balanced dataset.
Place alongside prepare_hpatches_pilot.py; run from the project root.
--plan-only checks point capacity without writing annotated images.
"""
import argparse
import hashlib
import shutil
from collections import Counter
from prepare_hpatches_pilot import (
    ALLOWED, HEIGHT, SEPARATION, LETTERS, PROMPT, SEED, resized,
    get_points, pair_pool, mark, cv2, np, random, json, html, Path, tqdm
)

OUT = Path('prepared/vc_images')
PLAN = Path('prepared/visual_correspondence_plan.jsonl')
MANIFEST = Path('prepared/visual_correspondence.jsonl')
REPORT = Path('reports/hpatches_final_report.json')
PREVIEW = Path('reports/hpatches_final_preview.html')
PLAN_REPORT = Path('reports/hpatches_plan_report.json')
PLAN_ID = OUT / '.plan_sha256'


def build_plan(total):
    rng = random.Random(SEED)
    seqs = sorted(Path(p) for p in json.loads(ALLOWED.read_text(encoding='utf-8')))
    if not seqs or len({s.name for s in seqs}) != len(seqs):
        raise ValueError('Empty or duplicate allowed sequence list')
    blocks, remainder = divmod(total // 4, len(seqs))
    extra = set(rng.sample(seqs, remainder))
    records = []
    for seq in tqdm(seqs, desc='Planning scenes'):
        quota = 4 * (blocks + (seq in extra))
        ref, S1 = resized(seq / '1.ppm')
        pts = get_points(ref)
        pools = {}
        for j in range(2, 7):
            target, H, pairs = pair_pool(seq, ref, S1, pts, j)
            if not pairs:
                continue
            xy = np.asarray([p for p, q in pairs])
            uv = np.asarray([q for p, q in pairs])
            order = list(range(len(pairs)))
            rng.shuffle(order)
            pools[j] = {'xy':xy,'uv':uv,'order':order,'H':H,'shape':target.shape,'used':[]}
        labels = list(LETTERS) * (quota // 4)
        rng.shuffle(labels)
        js = list(pools)
        rng.shuffle(js)
        count = 0
        for label in labels:
            result = None
            for j in js[count % max(1,len(js)):] + js[:count % max(1,len(js))]:
                pool = pools[j]
                xy, uv = pool['xy'], pool['uv']
                while pool['order']:
                    k = pool['order'].pop()
                    p, q = xy[k], uv[k]
                    # Distinct reference points for each original pair.
                    if any(np.linalg.norm(p-u) < 12 for u in pool['used']):
                        continue
                    d = np.linalg.norm(uv-q, axis=1)
                    possible = np.flatnonzero((d >= SEPARATION) & (d <= 650))
                    possible = sorted(possible, key=lambda i: (d[i],i))[:60]
                    rng.shuffle(possible)
                    wrong = []
                    for i in possible:
                        r = uv[i]
                        if all(np.linalg.norm(r-s) >= SEPARATION for s in wrong):
                            wrong.append(r)
                            if len(wrong) == 3:
                                break
                    if len(wrong) != 3:
                        continue
                    pool['used'].append(p)
                    result = (j,p,q,wrong,pool['H'],pool['shape'])
                    break
                if result is not None:
                    break
            if result is None:
                raise RuntimeError(f'{seq.name}: only {count}/{quota} suitable samples; no final images written by planning stage. Review quotas or point settings.')
            j,p,q,wrong,H,shape = result
            candidates = list(wrong)
            candidates.insert(LETTERS.index(label),q)
            projected = H @ np.array([*p,1.0])
            assert np.linalg.norm(projected[:2]/projected[2]-q) < 1e-6
            assert all(np.linalg.norm(a-b) >= SEPARATION-1e-8 for i,a in enumerate(candidates) for b in candidates[i+1:])
            idx = f'train_VC_{seq.name}_{count+1:04d}'
            paths = [OUT / f'{idx}_ref.png', OUT / f'{idx}_target.png']
            # Diagnostic: normalized coordinate nearest-neighbour shortcut.
            ref_wh = np.array([ref.shape[1],ref.shape[0]],dtype=float)
            target_wh = np.array([shape[1],shape[0]],dtype=float)
            nearest = int(np.argmin(np.linalg.norm(np.asarray(candidates)/target_wh-p/ref_wh,axis=1)))
            records.append({'idx':idx,'task':'Visual_Correspondence','sequence':seq.name,
                'source_paths':[(seq/'1.ppm').as_posix(),(seq/f'{j}.ppm').as_posix()],
                'images':[x.as_posix() for x in paths],
                'question':'Which point is corresponding to the reference point?',
                'choices':[f'Point {x}' for x in LETTERS], 'answer':f'({label})','prompt':PROMPT,
                'reference_point_xy':p.tolist(),'correct_target_xy':q.tolist(),
                'candidate_points_xy':{x:r.tolist() for x,r in zip(LETTERS,candidates)},
                'resized_homography':H.tolist(),'homography_file':(seq/f'H_1_{j}').as_posix(),
                'image_height':HEIGHT,'seed':SEED,'coordinate_shortcut_correct':nearest==LETTERS.index(label)})
            count += 1
    rng.shuffle(records)
    assert len(records)==total and len({r['idx'] for r in records})==total
    assert Counter(r['answer'] for r in records)=={f'({x})':total//4 for x in LETTERS}
    return records


def summary(records):
    counts=Counter(r['sequence'] for r in records)
    group={}
    for prefix,name in [('i_','illumination'),('v_','viewpoint')]:
        subset=[r for r in records if r['sequence'].startswith(prefix)]
        group[name]={'samples':len(subset),'scenes':len({r['sequence'] for r in subset}),
                     'coordinate_shortcut_accuracy':round(sum(r['coordinate_shortcut_correct'] for r in subset)/max(1,len(subset)),4)}
    return {'samples':len(records),'scenes':len(counts),'answer_distribution':dict(Counter(r['answer'] for r in records)),
            'scene_distribution':dict(sorted(counts.items())), 'unique_original_pairs':len({tuple(r['source_paths']) for r in records}),
            'change_types':group,'coordinate_shortcut_accuracy':round(sum(r['coordinate_shortcut_correct'] for r in records)/len(records),4),
            'seed':SEED,'min_candidate_separation_px':SEPARATION}


def valid(path, shape):
    if not path.is_file(): return False
    img=cv2.imread(str(path),cv2.IMREAD_COLOR)
    return img is not None and img.shape==shape


def write_image(path, img):
    tmp=path.with_suffix('.tmp.png')
    if not cv2.imwrite(str(tmp),img,[cv2.IMWRITE_PNG_COMPRESSION,3]) or not valid(tmp,img.shape):
        tmp.unlink(missing_ok=True)
        raise IOError(f'Cannot write valid image: {path}')
    tmp.replace(path)


def main():
    parser=argparse.ArgumentParser()
    parser.add_argument('--plan-only',action='store_true')
    parser.add_argument('--samples',type=int,default=4000)
    args=parser.parse_args()
    if args.samples<=0 or args.samples%4: parser.error('--samples must be positive and divisible by four')
    PLAN.parent.mkdir(parents=True,exist_ok=True)
    REPORT.parent.mkdir(parents=True,exist_ok=True)
    if PLAN.exists():
        records=[json.loads(line) for line in PLAN.read_text(encoding='utf-8').splitlines() if line.strip()]
        if len(records)!=args.samples:
            raise RuntimeError('Existing plan has a different sample count. Do not overwrite a plan with generated images; use a separate project or remove the plan only if no full images exist.')
        allowed={Path(p).as_posix() for p in json.loads(ALLOWED.read_text(encoding='utf-8'))}
        if any(Path(r['source_paths'][0]).parent.as_posix() not in allowed for r in records):
            raise RuntimeError('Allowed scenes have changed; existing plan must be reviewed.')
        print('Reusing existing plan:',PLAN)
    else:
        records=build_plan(args.samples)
        PLAN.write_text(''.join(json.dumps(r)+'\n' for r in records),encoding='utf-8')
    assert len({r['idx'] for r in records})==args.samples
    assert Counter(r['answer'] for r in records)=={f'({x})':args.samples//4 for x in LETTERS}
    report=summary(records)
    PLAN_REPORT.write_text(json.dumps(report,indent=2),encoding='utf-8')
    print(json.dumps(report,indent=2))
    if args.plan_only:
        print('PLAN COMPLETE — no annotated images generated. Review the shortcut diagnostics and scene coverage.')
        return
    OUT.mkdir(parents=True,exist_ok=True)
    plan_hash=hashlib.sha256(PLAN.read_bytes()).hexdigest()
    if PLAN_ID.exists() and PLAN_ID.read_text().strip()!=plan_hash:
        raise RuntimeError('Existing image directory belongs to a different plan.')
    if not PLAN_ID.exists() and any(OUT.glob('*.png')):
        raise RuntimeError('Existing images have no matching plan identifier.')
    PLAN_ID.write_text(plan_hash)
    free=shutil.disk_usage(OUT).free
    print(f'Free storage: {free/1e9:.2f} GB')
    # Conservative estimate from the user's pilot, plus reserve; existing files reduce remaining estimate.
    remaining=max(0,2*len(records)-sum(1 for _ in OUT.glob('*.png')))
    if free < remaining*2_200_000+5_000_000_000:
        raise RuntimeError('Insufficient free disk space for conservative estimate plus 5 GB reserve.')
    # Group by original pair so decoding/resizing is performed once per pair.
    groups={}
    for r in records: groups.setdefault(tuple(r['source_paths']),[]).append(r)
    with tqdm(total=len(records),desc='Rendering annotated pairs') as progress:
        for source, subset in sorted(groups.items()):
            ref,_=resized(Path(source[0])); target,_=resized(Path(source[1]))
            for r in subset:
                if shutil.disk_usage(OUT).free<5_000_000_000:
                    raise RuntimeError('Stopped to preserve 5 GB free space; rerun to resume.')
                paths=[Path(p) for p in r['images']]
                if not valid(paths[0],ref.shape):
                    img=ref.copy(); mark(img,r['reference_point_xy'],'REF'); write_image(paths[0],img)
                if not valid(paths[1],target.shape):
                    img=target.copy()
                    for label,point in r['candidate_points_xy'].items(): mark(img,point,label)
                    write_image(paths[1],img)
                progress.update(1)
    # Validate plan geometry and file existence independently before final manifest.
    for r in records:
        H=np.asarray(r['resized_homography']); p=np.asarray(r['reference_point_xy']); q=np.asarray(r['correct_target_xy'])
        h=H@np.array([*p,1.0]); assert np.linalg.norm(h[:2]/h[2]-q)<1e-6
        assert np.linalg.norm(np.asarray(r['candidate_points_xy'][r['answer'][1]])-q)<1e-6
        assert all(Path(x).is_file() for x in r['images'])
    MANIFEST.write_text(''.join(json.dumps(r)+'\n' for r in records),encoding='utf-8')
    report['storage_gb']=round(sum(Path(p).stat().st_size for r in records for p in r['images'])/1e9,3)
    report['annotated_images']=2*len(records)
    REPORT.write_text(json.dumps(report,indent=2),encoding='utf-8')
    rng=random.Random(SEED)
    sample=[]
    for label in LETTERS:
        subset=[r for r in records if r['answer']==f'({label})']; sample.extend(rng.sample(subset,min(25,len(subset))))
    rng.shuffle(sample)
    cards=[]
    for r in sample:
        imgs=''.join(f'<img src="{html.escape(Path(p).resolve().as_uri(),quote=True)}" loading="lazy">' for p in r['images'])
        cards.append(f'<section><h3>{html.escape(r["idx"])}</h3><div>{imgs}</div><p>Answer: <b>{r["answer"]}</b></p></section>')
    PREVIEW.write_text('<!doctype html><meta charset="utf-8"><title>HPatches final preview</title><style>body{font-family:Arial;margin:24px;background:#f1f2f3}section{background:white;padding:16px;margin:16px 0}section div{display:grid;grid-template-columns:1fr 1fr;gap:12px}img{width:100%;height:auto}</style><h1>HPatches final preview</h1>'+''.join(cards),encoding='utf-8')
    print(json.dumps(report,indent=2)); print('FINAL GENERATION COMPLETE — manual review required.'); print('Manifest:',MANIFEST,'\nPreview:',PREVIEW)

if __name__=='__main__': main()
```

### `audit_blink_vc_shortcut.py`

SHA-256: `b8439130eb74e6835c5a17f9e7f481f06b5ba4ca896ae0e5656bca05e4b698f0`

```python
"""Exploratory coordinate-only baseline on a fixed random BLINK VC subset.
Run from the project root. Open the generated HTML in a browser.
"""
import os
os.environ['HF_HOME'] = 'D:/AI_cache/huggingface'
os.environ['HF_HUB_CACHE'] = 'D:/AI_cache/huggingface/hub'
os.environ['HF_DATASETS_CACHE'] = 'D:/AI_cache/huggingface/datasets'
os.environ['HF_XET_CACHE'] = 'D:/AI_cache/huggingface/xet'
os.environ['OPENBLAS_NUM_THREADS'] = '1'
os.environ['OMP_NUM_THREADS'] = '1'
import json
import random
from pathlib import Path
from datasets import load_dataset

ROOT = Path('reports/blink_vc_shortcut_audit')
ROOT.mkdir(parents=True, exist_ok=True)
ds = load_dataset('BLINK-Benchmark/BLINK', 'Visual_Correspondence', split='val')
indices = random.Random(42).sample(range(len(ds)), min(40, len(ds)))
items = []
for i, index in enumerate(indices):
    r = ds[index]
    paths = []
    for j in (1, 2):
        name = f'{i:02d}_{j}.png'
        r[f'image_{j}'].convert('RGB').save(ROOT / name)
        paths.append(name)
    ans = r['answer'].strip()
    if ans not in ['(A)', '(B)', '(C)', '(D)']:
        raise ValueError(f'Unexpected answer: {ans}')
    items.append({'idx': str(r['idx']), 'images': paths, 'answer': ans[1]})
page = '''<!doctype html><meta charset="utf-8"><title>BLINK coordinate baseline audit</title>
<style>body{font:16px Arial;max-width:1200px;margin:24px auto;padding:0 14px;background:#f4f5f7;color:#222} .pair{display:grid;grid-template-columns:1fr 1fr;gap:12px;align-items:start} .frame{position:relative} img{display:block;width:100%;height:auto;cursor:crosshair} #dot{position:absolute;display:none;pointer-events:none;width:18px;height:18px;border:3px solid cyan;border-radius:50%;box-shadow:0 0 3px black;transform:translate(-50%,-50%)} button{padding:10px 18px;margin:4px;cursor:pointer} #status{font-weight:bold} </style>
<h1>BLINK Visual Correspondence: coordinate-only audit</h1><p>Click the center of REF on the left, then click the centers of A, B, C and D on the right in that order. The cyan marker indicates REF's normalized position. The script calculates the nearest candidate in normalized coordinates automatically. The score is hidden until the end. Skip any unreadable example.</p>
<p id="status"></p><div class="pair"><div><b>Reference</b><div class="frame"><img id="ref"></div></div><div><b>Target</b><div class="frame"><img id="target"><div id="dot"></div></div></div></div><p id="step"></p><p id="buttons"><button onclick="resetClicks()">Reset clicks</button><button onclick="finish(null)">Skip</button></p><p id="result"></p><button id="download" hidden>Save audit results</button>
<script>const items=__ITEMS__; let k=0, origin=null, points=[], results=[]; const letters=['A','B','C','D'],ref=document.getElementById('ref'),target=document.getElementById('target'),dot=document.getElementById('dot'),step=document.getElementById('step');
function resetClicks(){origin=null;points=[];dot.style.display='none';step.textContent='Click REF on the left image.';}
function show(){resetClicks();if(k===items.length){document.getElementById('buttons').hidden=true;document.querySelector('.pair').style.display='none';step.textContent='';let valid=results.filter(x=>x.prediction!==null), correct=valid.filter(x=>x.correct).length;document.getElementById('status').textContent='Audit complete';document.getElementById('result').textContent=`Correct: ${correct}/${valid.length}; skipped: ${results.length-valid.length}; coordinate-only accuracy: ${valid.length?(100*correct/valid.length).toFixed(2)+'%':'N/A'}`;document.getElementById('download').hidden=false;return;}document.getElementById('status').textContent=`Sample ${k+1} / ${items.length} — ${items[k].idx}`;ref.src=items[k].images[0];target.src=items[k].images[1];}
function coords(e,im){let r=im.getBoundingClientRect();return [(e.clientX-r.left)/r.width,(e.clientY-r.top)/r.height];}
ref.onclick=e=>{if(k>=items.length)return;origin=coords(e,ref);points=[];dot.style.left=(100*origin[0])+'%';dot.style.top=(100*origin[1])+'%';dot.style.display='block';step.textContent='Click the center of A on the right image.';};
target.onclick=e=>{if(!origin||k>=items.length)return;points.push(coords(e,target));if(points.length===4){let d=points.map(p=>Math.hypot(p[0]-origin[0],p[1]-origin[1]));finish(letters[d.indexOf(Math.min(...d))]);}else{step.textContent='Click the center of '+letters[points.length]+' on the right image.';}};
function finish(p){if(k>=items.length)return;results.push({idx:items[k].idx,prediction:p,answer:items[k].answer,correct:p===items[k].answer,reference_xy:origin,candidate_xy:points});k++;show();}
document.getElementById('download').onclick=()=>{let a=document.createElement('a');a.href=URL.createObjectURL(new Blob([JSON.stringify({seed:42,split:'val',results},null,2)],{type:'application/json'}));a.download='blink_vc_coordinate_audit.json';a.click();URL.revokeObjectURL(a.href);};show();</script>'''
(ROOT / 'audit.html').write_text(page.replace('__ITEMS__', json.dumps(items).replace('</','<\\/')), encoding='utf-8')
print('Audit generated:', (ROOT / 'audit.html').resolve())
print('Samples:', len(items))
```

### `export_training_data.py`

SHA-256: `43d44012d8011c5a91d7b3e0163d895fa7bff5373aa7fbc697a9b8acc7688984`

```python
"""Validate and export separate portable Qwen-style training manifests.
Run from the dataset preparation project root. Does not copy or alter images.
"""
import json
import hashlib
from pathlib import Path
from collections import Counter
from PIL import Image
from tqdm import tqdm

ROOT = Path.cwd().resolve()
OUT = ROOT / 'training'
REPORT = ROOT / 'reports' / 'training_export_report.json'
TASKS = {
    'spatial_relation': ('Spatial_Relation', 1, ['yes', 'no']),
    'visual_similarity': ('Visual_Similarity', 3, ['the second image', 'the third image']),
    'visual_correspondence': ('Visual_Correspondence', 2, ['Point A', 'Point B', 'Point C', 'Point D']),
}


def require(condition, message):
    if not condition:
        raise ValueError(message)


def build():
    all_exports, report, image_sizes = {}, {}, {}
    for name, (task, image_count, choices) in TASKS.items():
        source = ROOT / 'prepared' / f'{name}.jsonl'
        data = source.read_bytes()
        rows = [json.loads(line) for line in data.decode('utf-8').splitlines() if line.strip()]
        require(len(rows) == 4000, f'{name}: expected 4000 records, got {len(rows)}')
        ids, keys, paths, exports = set(), set(), set(), []
        labels = Counter()
        for r in tqdm(rows, desc=f'Validating {name}'):
            idx = r['idx']
            require(idx not in ids, f'Duplicate ID: {idx}')
            ids.add(idx)
            require(r['task'] == task, f'Wrong task: {idx}')
            require(r['choices'] == choices, f'Wrong choices: {idx}')
            require(len(r['images']) == image_count, f'Wrong image count: {idx}')
            answer = r['answer']
            require(answer in [f'({c})' for c in 'ABCD'[:len(choices)]], f'Invalid answer: {idx}')
            require(isinstance(r['prompt'], str) and r['prompt'].strip(), f'Missing prompt: {idx}')
            require(all(f'({c}) {choice}' in r['prompt'] for c, choice in zip('ABCD', choices)), f'Prompt options mismatch: {idx}')
            if name == 'spatial_relation':
                require(r['original_label'] in (0, 1) and answer == ('(A)' if r['original_label'] == 1 else '(B)'), f'VSR label mismatch: {idx}')
            elif name == 'visual_similarity':
                votes = (r['left_vote'], r['right_vote'])
                require(votes in [(1, 0), (0, 1)] and r['votes'] >= 6 and r['split'] == 'train', f'NIGHTS annotation mismatch: {idx}')
                require(answer == ('(A)' if votes == (1, 0) else '(B)'), f'NIGHTS label mismatch: {idx}')
                require(r['images'] == [(Path('raw/nights') / p).as_posix() for p in r['source_paths']], f'NIGHTS image order mismatch: {idx}')
            rels = []
            for image in r['images']:
                p = (ROOT / image).resolve()
                require(p.is_relative_to(ROOT), f'Image outside project: {image}')
                rel = p.relative_to(ROOT).as_posix()
                if rel not in image_sizes:
                    with Image.open(p) as im:
                        im.load()
                    image_sizes[rel] = p.stat().st_size
                paths.add(rel)
                rels.append(rel)
            require(len(set(rels)) == image_count, f'Repeated image path within sample: {idx}')
            key = (tuple(rels), ' '.join(r['prompt'].lower().split()))
            require(key not in keys, f'Duplicate sample: {idx}')
            keys.add(key)
            labels[answer] += 1
            exports.append({'idx': idx, 'task': task, 'messages': [
                {'role': 'user', 'content': [{'type': 'image', 'image': p} for p in rels] + [{'type': 'text', 'text': r['prompt']}]},
                {'role': 'assistant', 'content': [{'type': 'text', 'text': answer}]},
            ]})
        expected = {f'({c})': 4000 // len(choices) for c in 'ABCD'[:len(choices)]}
        require(dict(labels) == expected, f'{name}: unexpected answer counts {labels}')
        report[name] = {'samples': len(exports), 'unique_images': len(paths), 'image_references': len(exports)*image_count,
                        'answer_distribution': dict(labels), 'image_storage_gb': round(sum(image_sizes[p] for p in paths)/1e9, 3),
                        'source_sha256': hashlib.sha256(data).hexdigest()}
        if name == 'visual_correspondence':
            report[name]['quality_status'] = 'provisional_pending_shortcut_review'
            report[name]['scenes'] = len({r['sequence'] for r in rows})
        all_exports[name] = exports
    report['total'] = {'samples': sum(len(v) for v in all_exports.values()), 'unique_images': len(image_sizes),
                       'image_storage_gb': round(sum(image_sizes.values())/1e9, 3)}
    OUT.mkdir(exist_ok=True)
    REPORT.parent.mkdir(exist_ok=True)
    for name, rows in all_exports.items():
        target = OUT / f'{name}.jsonl'
        temp = target.with_suffix('.tmp')
        with temp.open('w', encoding='utf-8') as f:
            for row in rows:
                f.write(json.dumps(row, ensure_ascii=False) + '\n')
        temp.replace(target)
    REPORT.write_text(json.dumps(report, indent=2), encoding='utf-8')
    print(json.dumps(report, indent=2))
    print('\nEXPORT PASSED. Manifests saved to training/.')
    print('HPatches remains provisional; this is not a fine-tuning run.')


if __name__ == '__main__':
    build()
```

## Appendix B. Scripts supplied inline in the conversation

These reproduce the operational code from the chat. Formatting/comments may differ; local exact script bytes were not available. Evaluation export was confirmed successful on the user's machine; transfer-list execution is not confirmed.

### `export_evaluation_data.py`

```python
import os

os.environ["HF_HOME"] = "D:/AI_cache/huggingface"
os.environ["HF_HUB_CACHE"] = "D:/AI_cache/huggingface/hub"
os.environ["HF_DATASETS_CACHE"] = "D:/AI_cache/huggingface/datasets"
os.environ["HF_XET_CACHE"] = "D:/AI_cache/huggingface/xet"
os.environ["OPENBLAS_NUM_THREADS"] = "1"
os.environ["OMP_NUM_THREADS"] = "1"
os.environ["MKL_NUM_THREADS"] = "1"

import json
import hashlib
from pathlib import Path
from collections import Counter
from datasets import load_dataset
from tqdm import tqdm

REPO = "BLINK-Benchmark/BLINK"
SPLIT = "val"
TASKS = ["Spatial_Relation", "Visual_Similarity", "Visual_Correspondence",
         "Relative_Depth", "Art_Style", "Forensic_Detection"]
ROOT = Path("evaluation")
REPORT = Path("reports/evaluation_export_report.json")
ROOT.mkdir(parents=True, exist_ok=True)
REPORT.parent.mkdir(parents=True, exist_ok=True)
report = {"dataset": REPO, "split": SPLIT, "tasks": {}}

for task in TASKS:
    print(f"\nExporting {task}...")
    dataset = load_dataset(REPO, task, split=SPLIT)
    task_dir = ROOT / task
    image_dir = task_dir / "images"
    image_dir.mkdir(parents=True, exist_ok=True)
    output = task_dir / "data.jsonl"
    records = []
    image_count = 0
    seen_ids = set()
    for sample in tqdm(dataset, desc=task):
        idx = sample["idx"]
        if idx in seen_ids:
            raise ValueError(f"Duplicate ID: {idx}")
        seen_ids.add(idx)
        images = []
        # Preserve official BLINK image ordering
        for i in range(1, 5):
            image = sample.get(f"image_{i}")
            if image is None:
                continue
            path = image_dir / f"{idx}_{i}.png"
            image.convert("RGB").save(path)
            images.append(path.as_posix())
            image_count += 1
        if not images:
            raise ValueError(f"No images: {idx}")
        choices = sample["choices"]
        answer = sample["answer"]
        if not sample["prompt"]:
            raise ValueError(f"Missing prompt: {idx}")
        if not choices or not answer:
            raise ValueError(f"Missing answer: {idx}")
        # User input only — no ground-truth answer
        content = [{"type": "image", "image": path} for path in images]
        content.append({"type": "text", "text": sample["prompt"]})
        record = {"idx": idx, "task": task, "split": SPLIT, "images": images,
                  "question": sample["question"], "choices": choices,
                  "answer": answer, "prompt": sample["prompt"],
                  "messages": [{"role": "user", "content": content}]}
        records.append(record)
    assert len(records) == len(dataset)
    with output.open("w", encoding="utf-8") as f:
        for record in records:
            f.write(json.dumps(record, ensure_ascii=False) + "\n")
    report["tasks"][task] = {
        "samples": len(records), "image_references": image_count,
        "answer_distribution": dict(Counter(r["answer"] for r in records)),
        "manifest": output.as_posix(),
        "manifest_sha256": hashlib.sha256(output.read_bytes()).hexdigest(),
        "dataset_fingerprint": dataset._fingerprint
    }
    print("Samples:", len(records))
    print("Images:", image_count)
    print("Saved to:", output)

report["total_samples"] = sum(t["samples"] for t in report["tasks"].values())
report["total_image_references"] = sum(t["image_references"] for t in report["tasks"].values())
report["storage_gb"] = round(sum(p.stat().st_size for p in ROOT.rglob("*") if p.is_file()) / 1e9, 3)
REPORT.write_text(json.dumps(report, indent=4), encoding="utf-8")
print("\nEVALUATION EXPORT COMPLETED!")
print(json.dumps(report, indent=4))
print("\nReport saved to:", REPORT)
```

### `create_transfer_list.py`

```python
import json
from pathlib import Path

files = set()
# Collect training manifests
manifests = sorted(Path("training").glob("*.jsonl"))
# Collect evaluation manifests
manifests += sorted(Path("evaluation").rglob("data.jsonl"))
for manifest in manifests:
    files.add(manifest.as_posix())
    with manifest.open("r", encoding="utf-8") as f:
        for line in f:
            record = json.loads(line)
            for message in record["messages"]:
                for item in message["content"]:
                    if item["type"] == "image":
                        path = Path(item["image"])
                        if path.is_absolute():
                            raise ValueError(f"Absolute path: {path}")
                        if not path.is_file():
                            raise FileNotFoundError(path)
                        files.add(path.as_posix())
# Include reproducibility reports
for path in Path("reports").glob("*.json"):
    files.add(path.as_posix())
# Calculate total size
total_bytes = sum(Path(p).stat().st_size for p in files)
# Create transfer list
with open("transfer_files.txt", "w", encoding="utf-8", newline="\n") as f:
    for path in sorted(files):
        f.write(path + "\n")
print("Manifests:", len(manifests))
print("Total files:", len(files))
print(f"Total size: {total_bytes / 1e9:.3f} GB")
print("Transfer list saved: transfer_files.txt")
```

---

**END OF HANDOVER — cutoff is the GPU training-duration question and its answer.** No subsequent dataset reduction decisions are included.
