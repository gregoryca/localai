# LocalAI NVMe SSD Migration & Hardware Reference Guide

## System Context & Environment
- **Host Machine:** `gregory@alienware` (Ubuntu Linux)
- **GPU:** NVIDIA GeForce GTX 1080 (8 GB VRAM, Pascal `sm_61`)
- **System RAM:** 16 GB (`~14.2 GiB` available to containers)
- **New Storage:** Western Digital SN740 512GB M.2 NVMe PCIe 4.0 SSD
- **LocalAI Deployment Directory:** `/home/gregory/srv/localai`
- **Container Name:** `localai` (Docker, host networking, NVIDIA GPU passthrough)
- **Existing Bind Mounts:**
  - `/home/gregory/srv/localai/models` -> `/models`
  - `/home/gregory/srv/localai/backends` -> `/backends`

---

## Step-by-Step NVMe Migration Plan

### 1. Identify the New NVMe Drive
After physically installing the WD SN740 512GB SSD and booting Ubuntu, locate its block device name:

```bash
lsblk -f
```

Identify the unformatted 512 GB NVMe device (typically `/dev/nvme1n1` or `/dev/nvme0n1`). Verify it has no partitions or existing OS files before proceeding.

### 2. Format the NVMe Drive as `ext4`
Format the drive with `ext4` (optimal for `llama.cpp` `mmap` performance on Linux):

```bash
sudo mkfs.ext4 -L localai-nvme /dev/nvme0n1
```

*(Replace `nvme0n1` with the actual device name from `lsblk -f`).*

### 3. Stop LocalAI and Prepare the Mount Point
Stop the running LocalAI container and move the existing `models` directory aside so the NVMe can mount directly onto `/home/gregory/srv/localai/models` without changing any Docker volume paths:

```bash
cd /home/gregory/srv/localai
docker compose down || docker stop localai
mv models models_old
mkdir models
```

### 4. Configure Persistent Mounting in `/etc/fstab`
Retrieve the UUID of the newly formatted NVMe partition:

```bash
sudo blkid /dev/nvme1n1
```

Edit `/etc/fstab` (`sudo nano /etc/fstab`) and append the following entry (replacing `YOUR-UUID-HERE` with the actual UUID):

```text
UUID=YOUR-UUID-HERE /home/gregory/srv/localai/models ext4 defaults,noatime 0 2
```

Mount all filesystems and assign ownership to user `gregory`:

```bash
sudo mount -a
sudo chown -R gregory:gregory /home/gregory/srv/localai/models
```

Verify the mount is active and shows ~512 GB capacity:

```bash
df -h /home/gregory/srv/localai/models
```

### 5. Migrate Existing Models and Restart LocalAI
Copy all existing GGUF models, `mmproj` files, and YAML configs onto the NVMe SSD:

```bash
cd /home/gregory/srv/localai
cp -av models_old/* models/
```

Start the LocalAI container:

```bash
docker compose up -d || docker start localai
```

### 6. Verify and Clean Up Old Backup
1. Confirm LocalAI is healthy and loads models cleanly:
   ```bash
   curl -s http://localhost:8080/system | jq '.loaded_models'
   ```
2. Once verified, remove the old backup directory on the primary drive to reclaim disk space:
   ```bash
   rm -rf /home/gregory/srv/localai/models_old
   ```

---

## Optional: Moving Both `models` and `backends` onto the NVMe
If you also want CUDA `llama-cpp` backend binaries (typically 5–10 GB) stored on the NVMe SSD:
1. Mount the NVMe to `/mnt/localai-nvme` in `/etc/fstab` instead of `/home/gregory/srv/localai/models`.
2. Create `/mnt/localai-nvme/models` and `/mnt/localai-nvme/backends`.
3. Copy both `models_old/*` and `backends_old/*` into those subdirectories and symlink or bind-mount them to `/home/gregory/srv/localai/models` and `/home/gregory/srv/localai/backends`.

---

## Operational Notes for LLM Configuration on This Hardware
- **Keep `mmap: true` enabled** in all LocalAI model YAMLs so `llama.cpp` streams weights directly from the PCIe 4.0 NVMe during model swaps.
- **Set `LOCALAI_MAX_ACTIVE_BACKENDS=1`** in LocalAI runtime settings or Docker environment variables so LocalAI automatically unloads the previous model before loading the next one (preventing 8 GB VRAM / 16 GB RAM Out-Of-Memory crashes).
- **Avoid NVMe swap for LLM inference:** Do not rely on Linux swap files on the NVMe to run models larger than 14B; streaming layers from swap drops inference below `0.3 tokens/sec`.
