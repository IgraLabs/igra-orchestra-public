# Igra Node Operators FAQ

## 1. GETTING STARTED

<details>
<summary><b>Q: How do I start setting up my Igra node?</b></summary>

**A:** Follow the official setup guides:

**Backend Node Setup (Required):**
- Follow the [Quick Setup Guide for Pre-built Images](https://github.com/IgraLabs/igra-orchestra-public/blob/main/doc/quick-setup-prebuilt.md)
- This sets up the core node components needed for network participation

**RPC Setup (Optional):**
- Once your backend is stable and synced, you can add RPC functionality
- Follow the [RPC Setup Guide](https://github.com/IgraLabs/igra-orchestra-public/blob/main/doc/quick-setup-rpc.md)
- RPC allows your node to serve as an access point for users and applications

</details>

<details>
<summary><b>Q: Where do I get the HEALTH_CHECK_API_KEY?</b></summary>

**A:** Use this key: `v021-k7m9p2x8w4q1n6v3z5r0j8c4y7u2a9s6`

Add it to your `.env` file:
```bash
HEALTH_CHECK_API_KEY=v021-k7m9p2x8w4q1n6v3z5r0j8c4y7u2a9s6
```

</details>

<details>
<summary><b>Q: What should my NODE_ID be?</b></summary>

**A:** Choose any unique name you want to identify your node. This name will appear on the public dashboard at https://grafana.igralabs.com/public-dashboards/5de66581390e434a823a2206237f793b

Set it in your `.env` file:
```bash
NODE_ID=your-unique-name
```

</details>

<details>
<summary><b>Q: What OS should I use?</b></summary>

**A:** Any Docker-supported operating system will work:
- **Linux:** Ubuntu 24.04 (most common choice by operators), Debian, etc.
- **Windows:** Docker Desktop for Windows (uses WSL2 backend) or WSL manually
- **macOS:** Docker Desktop for Mac
- **Note:** Ubuntu Server is lighter (no desktop GUI overhead) and most commonly used by node operators

</details>

<details>
<summary><b>Q: Where can I get help?</b></summary>

**A:**
**Igra Discord:** https://discord.gg/wmSjyw27

</details>

---

## 2. HARDWARE & SYSTEM REQUIREMENTS

<details>
<summary><b>Q: What are the actual hardware requirements?</b></summary>

**A: MINIMUM REQUIREMENTS:**
- **CPU:** 8 cores (≥3.0 GHz)
- **RAM:** 32GB
- **Storage:** 1.5TB NVMe SSD
- **Network:** Shared 1 Gbps

**RECOMMENDED SPECS:**
- **CPU:** 16 cores (≥3.5 GHz)
- **RAM:** 48-64GB
- **Storage:** 3-4TB NVMe SSD (7000+ IOPS)
- **Network:** Dedicated 1 Gbps (<10ms latency)

**IMPORTANT:** Running with less than 32GB RAM may cause Docker to shutdown containers and stall your node.

</details>

<details>
<summary><b>Q: I only have 16-24GB RAM. Can I still run a node?</b></summary>

**A:** Yes, with a workaround. Connect to a public Kaspa node instead of running Kaspa locally:
```bash
KASPAD_HOST=<public-kaspa-ip>
```
Add this to your `.env` file to reduce local resource usage.

</details>

<details>
<summary><b>Q: How much storage do I actually need?</b></summary>

**A:** Based on operator experience:
- **Kaspa testnet node alone:** ~45GB
- **Initial database download:** ~100GB compressed
- **After extraction:** ~250GB
- **Recommended minimum:** 1TB

</details>

<details>
<summary><b>Q: My Ubuntu installation only uses 100GB of my 3TB drive. What do I do?</b></summary>

**A:** Ubuntu's LV doesn't use full disk by default. Resize it:
```bash
# Follow these instructions:
# https://askubuntu.com/questions/1417938/ubuntu-does-not-use-full-disk-space-how-to-extend
```

</details>

---

## 3. INSTALLATION & SETUP ISSUES

<details>
<summary><b>Q: I get "Permission denied (publickey)" when running setup-repos.sh</b></summary>

**A:** You need to configure SSH keys for your GitHub account:
1. Create an SSH key for your GitHub email
2. Add the public key to your GitHub account
3. Video tutorial: https://www.youtube.com/watch?v=w22huz8lFsA

</details>

<details>
<summary><b>Q: Docker permission denied error</b></summary>

**A:** Ubuntu doesn't give the installation user Docker permissions by default.

**Solution:**
```bash
# Add your user to docker group
sudo usermod -aG docker $USER
# Give docker group permissions
sudo chmod 666 /var/run/docker.sock
# OR restart your session/reboot
```

**Verify it works:**
```bash
docker run hello-world
```

**Full guide:** https://linuxhandbook.com/docker-permission-denied/

</details>

<details>
<summary><b>Q: "keys/jwt.hex: No such file or directory" error</b></summary>

**A:** The keys directory doesn't exist. Create it first:
```bash
mkdir -p keys
openssl rand -hex 32 > keys/jwt.hex
```

</details>

<details>
<summary><b>Q: I get errors about run-igra-dev-el.sh or genesis.template.json being directories</b></summary>

**A:** These were created as empty directories by Docker. Fix:
1. Delete the empty directories
2. Make sure `USE_PREBUILT_IMAGES=true` is set in your `.env`
3. Run `./setup-repos.sh` again to download the correct files

</details>

<details>
<summary><b>Q: GLIBC_2.38 or CXXABI_1.3.15 not found error</b></summary>

**A:** Debian bookworm-slim has older library versions. Update the Dockerfile:
```bash
cd ~/igra-orchestra-public/build
sed -i 's/FROM debian:bookworm-slim/FROM ubuntu:24.04/' ./Dockerfile.kaspad
```
Then rebuild the images.

</details>

---

## 4. SYNC & PERFORMANCE ISSUES

<details>
<summary><b>Q: How long does sync take?</b></summary>

**A:** Varies greatly:
- **With good hardware (50 blocks/sec):** ~21-28 hours from zero
- **Average hardware (30-35 blocks/sec):** ~28-35 hours
- **Slow sync (1-2 blocks/sec):** 35+ days (indicates a problem)

</details>

<details>
<summary><b>Q: My sync is extremely slow (1-2 blocks/second). What's wrong?</b></summary>

**A:** Several possible causes:
1. **Insufficient hardware** - especially RAM (need 32GB minimum)
2. **CPU bottleneck** - Kaspad can use 80% CPU and 10GB RAM during sync
3. **Disk I/O issues** - use NVMe SSD, not regular HDD
4. **Need more Kaspa peers** - add peer: `KASPAD_ADD_PEER=37.27.122.164` in `.env`

</details>

<details>
<summary><b>Q: How many blocks need to be synced?</b></summary>

**A:** Check current network block height:
```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  https://caravel.igralabs.com:8545/ | jq -r '.result' | xargs printf "%d\n"
```

</details>

<details>
<summary><b>Q: Database download appears hung/frozen</b></summary>

**A:** It's not hung - the script is unzipping the file to `/dev/null` to test for corruption. This can take 15-30 minutes. Be patient.

</details>

<details>
<summary><b>Q: My node stops/stalls at specific blocks (600k, 3.1M, 3.4M, 3.8M)</b></summary>

**A:** This is a known issue requiring code-level fixes. Current status:
- **Timeline:** 5-7 days development + 2-3 days testing (as of the logs)
- **Action:** Hold off on restarts until update is deployed
- **Update:** v0.2.2 has addressed many of these issues - update to latest version

</details>

<details>
<summary><b>Q: Reorg loops causing my node to stall</b></summary>

**A:** Restart your node:

```bash
docker compose --profile backend down
docker compose --profile backend up -d
```

</details>

---

## 5. DOCKER & CONTAINER ISSUES

<details>
<summary><b>Q: viaduct container exits with error 101</b></summary>

**A:** Error message: "Our root block has no parent in the storage, can't continue w/o archival node"

**Cause:** Viaduct database is outdated (backups become invalid after ~36 hours due to Kaspa pruning)

**Solution:**
1. Download the latest database dump from S3
2. Restore it
3. Restart the service

**Note:** Backups are only needed for cold starts, not for restarts if nodes were running.

</details>

<details>
<summary><b>Q: node-push-client shows "unhealthy" status</b></summary>

**A:** Multiple causes:
1. **API key not set** - verify `HEALTH_CHECK_API_KEY` in `.env`
2. **NODE_ID not set** - add unique `NODE_ID` to `.env`
3. **Using old version** - restart with latest:
```bash
docker compose restart node-health-check-client --pull always
```

</details>

<details>
<summary><b>Q: My node rebuilds from block 0 on every restart</b></summary>

**A:** This is expected behavior currently. Warm start feature is not yet implemented but is in the development pipeline (ETA: ~1 month as part of v2 viaduct).

</details>

<details>
<summary><b>Q: Disk is full - logs filled up all space</b></summary>

**A:** Logs can fill rapidly when nodes are stuck. Solutions:
1. **Limit log size:** Set to 10GB max
2. **Set up log rotation**
3. **Clean old logs regularly**
4. **Ensure you have adequate storage** (1TB recommended)

</details>

---

## 6. RPC SETUP & CONFIGURATION

<details>
<summary><b>Q: 404 page not found error when testing RPC</b></summary>

**A:** Several fixes needed:

**For HTTP setup (no domain):**
1. Set in `.env`: `IGRA_ORCHESTRA_DOMAIN=localhost`
2. In `docker-compose.yml`, set: `traefik.http.routers.rpc0.tls=false`
3. Comment out the 3 certificate lines as per guide
4. Restart:
```bash
docker compose --profile frontend-w1 down
docker compose --profile frontend-w1 up -d --pull always
```

**Important:** Don't forget to include the port `:8545` in your URL:
```bash
curl -X POST http://localhost:8545/{your_access_token} \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

</details>

<details>
<summary><b>Q: Localhost requests give 404, but external requests work</b></summary>

**A:** This is how Traefik routing works. To test locally, you must make requests from outside so traffic routes through the Traefik container correctly. Use your domain or ngrok for testing.

</details>

<details>
<summary><b>Q: Traefik giving "Permanent Redirect" (308 error)</b></summary>

**A:** Traefik is trying to force HTTPS. Check:
1. TLS settings in docker-compose.yml
2. Certificate configuration
3. Logs: `docker logs traefik`

</details>

<details>
<summary><b>Q: Where do I get tKAS for RPC testing?</b></summary>

**A:** Use the Kaspa testnet faucet:
https://faucet-tn10.kaspa.org/

</details>

<details>
<summary><b>Q: Where do I get iKAS for testing?</b></summary>

**A:** Use the Igra testnet faucet:
```bash
curl https://igra-faucet-ec24dbd67d05.herokuapp.com/admin/balance \
  -H "X-API-Key: 9fb27a48631c486b9e5937ac140829d6"
```
Note: This API key is shared among all users.

</details>

<details>
<summary><b>Q: kaswallet-create binary not found</b></summary>

**A:** Old cached images. Clean and pull fresh:
```bash
docker compose --profile frontend down
docker system prune -a
docker compose --profile frontend up -d --pull always
```

</details>

<details>
<summary><b>Q: MetaMask/Rabby wallet requests fail with deserialization error</b></summary>

**A:** These wallets sometimes send requests without `params:[]` field. This was fixed in the public RPC endpoint. Make sure you're running the latest version (v0.2.2+).

</details>

---

## 7. WALLET & TRANSACTION ISSUES

<details>
<summary><b>Q: "Insufficient funds" error even though wallet has balance</b></summary>

**A:** This is usually a temporary gRPC connection issue. The transaction will be retried automatically. Check your wallet connection and wait a moment.

</details>

<details>
<summary><b>Q: Cannot send transactions - UTXO exhaustion error</b></summary>

**A:** If your Kaspa wallet has many small transactions (UTXOs), you need to consolidate them:

**Problem:** Wallets with many UTXOs cannot send large amounts

**Solution:** Perform UTXO compounding (consolidation)
- The only reliable method: Run Kaspa NG on Linux in developer mode
- Select "Integrated Node" type (doesn't require RPC)
- Regular RPC connections often fail for compounding

</details>

<details>
<summary><b>Q: Entry transactions don't show in Kaspa NG UI</b></summary>

**A:** Known issue. When sending entry transactions from Kaspa to L2:
- Balance is correctly deducted
- Transaction succeeds on-chain
- But transaction is NOT displayed in Kaspa NG's transaction list
- Only balance change is visible
- Check actual status on explorer: https://explorer-tn10.kaspa.org/

**Note:** Wallet developers need to add support for displaying L2 transactions.

</details>

---

## 8. MONITORING & VERIFICATION

<details>
<summary><b>Q: How do I know if my node is running correctly?</b></summary>

**A:** Multiple ways to check:

**1. Check if your node appears on the network:**
- Grafana dashboard: https://grafana.igralabs.com/public-dashboards/5de66581390e434a823a2206237f793b
- Health monitor: http://65.108.195.238:8090/status

**2. Check block progression:**
```bash
docker logs -f block-builder | docker run -i --rm --entrypoint /app/reorg_analyzer igranetwork/block-builder:latest
```
Should show blocks building rapidly (>10 blocks/second during sync)

**3. Check container status:**
```bash
docker ps
```
All containers should show "healthy" or "running"

**4. Compare your block height:**
```bash
# Your node
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  http://localhost:8545/{token} | jq -r '.result' | xargs printf "%d\n"

# Reference
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  https://caravel.igralabs.com:8545/ | jq -r '.result' | xargs printf "%d\n"
```
</details>

<details>
<summary><b>Q: What should logs look like when everything is working?</b></summary>

**A:**
- **execution-layer:** Should show "Status connected_peers=X latest_block=Y" updates
- **block-builder:** Should show continuous block generation
- **viaduct:** Should show Kaspa blocks being processed and IGRA transactions found
- **node-push-client:** Should push checkpoint blocks every 32 blocks

</details>

<details>
<summary><b>Q: Useful monitoring tools?</b></summary>

**A:** Install Portainer for easy container management:
```bash
# Quick install video: https://www.youtube.com/watch?v=ljDI5jykjE8
```
Shows container status, logs, and makes troubleshooting easier.

</details>

---

## 9. UPDATES & MAINTENANCE

<details>
<summary><b>Q: How do I update to the latest version?</b></summary>

**A:**
```bash
cd ~/igra-orchestra-public
git pull
docker compose --profile backend down
docker compose --profile backend up -d --pull always
```

**Optional cleanup:**
```bash
docker system prune -a
```

</details>

---

## 10. KNOWN ISSUES & WORKAROUNDS

<details>
<summary><b>Q: What are the current known issues?</b></summary>

**A:** As of the latest updates:

1. **No warm start** - Node rebuilds from block 0 on every restart
   - **ETA fix:** mid-November (will be part of v2 viaduct)

2. **Nodes stalling after reaching sync** - Especially after reorgs
   - **Status:** Fixed in v0.2.2+ for most cases
   - **Workaround:** Restart with latest version

3. **Execution layer infinite loop** - Repeating same messages
   - **Status:** Will be addressed in v2

4. **Slow sync speeds** - Can take 35+ days with inadequate hardware
   - **Workaround:** Ensure minimum specs (32GB RAM, NVMe SSD)

5. **Database backups expire** - Become invalid after ~36 hours
   - **Reason:** Kaspa pruning intervals
   - **Solution:** Download fresh dump from S3

</details>

---

## 11. TROUBLESHOOTING COMMON ERRORS

<details>
<summary><b>Q: "Failed to pull image" errors</b></summary>

**A:**
1. Check Docker Hub is accessible
2. Verify image names in docker-compose.yml
3. Try manual pull:
```bash
docker pull igranetwork/block-builder:latest
```

</details>

<details>
<summary><b>Q: "Out of space" errors during database download</b></summary>

**A:**
1. Check available space: `df -h`
2. Resize LV if Ubuntu didn't use full disk (see Q above)
3. Need at least 300GB free for extraction

</details>

<details>
<summary><b>Q: System disk filling even with volumes redirected</b></summary>

**A:** Docker logs and container data may still write to system disk. Check:
```bash
du -sh /var/lib/docker/
docker system df
```

</details>

<details>
<summary><b>Q: Database download speed limited to 100mbps</b></summary>

**A:** This is typically not a bucket limit. Check your ISP connection speed. The S3 bucket has no imposed rate limits.

</details>

---
