---
name: fnos-vm-create
description: >-
  Create, verify and delete throwaway fnOS (飞牛 OS / 飞牛私有云 / trimOS) test VMs on the
  cubestack KubeVirt cluster from the golden disk image — a CSI clone of a snapshot, running in
  ~15 s, self-configured by a first-boot agent in ~2 min. Use this whenever the user asks to
  开一台 fnOS 测试机 / 建一台 fnOS 虚拟机 / create a fnOS VM / 起一台飞牛, wants a VM with a given
  device (host) name, vCPU count, memory size, a larger or smaller system disk, or extra blank
  data disks, or wants an *uninitialized* fnOS to walk its own first-run setup wizard
  (未初始化的 fnOS / 全新安装体验 / 走一遍初始引导). Also use it to wait for a clone to become ready,
  to check that a clone got its own machine id / SSH host keys, and to delete clones again.
  Skip for: building or rebuilding the golden image itself, non-fnOS VMs (use
  suanova-dev-vm for those), and DSH/WeKnora work on an existing VM.
---

# fnOS test VM creation

Ground truth for everything here is `mvp/tools/fnos-golden/` in the `rag` repo
(`/Users/elgnay/workspaces/gitea/rag/mvp/tools/fnos-golden/`):

| Path | What it is |
|---|---|
| `mkfnosvm.sh` | the only interface you need: `create` / `ready` / `delete` / `list` |
| `verify-clone.sh` | waits for a clone, then dumps the first-boot evidence (or probes an uninitialized one) |
| `probe-uninit.py` | read-only proof that a clone is uninitialized (`hasUsers=false`, port 22 closed) |
| `fnos-firstboot.py`, `fnos-firstboot.service` | the in-guest agent baked into the image (do not run by hand) |
| `mvp/fnos-golden-image.zh.md` | the design, the two clone-blocking pitfalls, the rebuild procedure |

Run everything from `mvp/tools/fnos-golden/`. The scripts already know the cluster; **do not
hand-write the VM/PVC YAML** — the `create` options exist so you never have to.

```bash
cd mvp/tools/fnos-golden
```

## Quick start

```bash
# a configured VM: device name = the VM name, 4 vCPU / 8Gi / 160Gi system disk
./mkfnosvm.sh create demo && ./mkfnosvm.sh ready demo && ./verify-clone.sh demo

# name it, size it, give it two extra blank data disks
./mkfnosvm.sh create demo2 --hostname nas-lab --cores 2 --memory 4Gi \
                          --disk-size 200Gi --data 20Gi --data 100Gi
./mkfnosvm.sh ready demo2

# an unconfigured fnOS: its own setup wizard is waiting on the web UI
./mkfnosvm.sh create raw --uninitialized
./mkfnosvm.sh ready raw --uninitialized
./verify-clone.sh raw --uninitialized

# housekeeping
./mkfnosvm.sh list
./mkfnosvm.sh delete demo2
```

`create` prints the VM name, IP, URL and the mode; `ready` blocks until the clone is actually
usable (configured: SSH plus the `first-boot.done` marker; uninitialized: the web UI answers).

## Options (all of `create`)

| Option | Default | Meaning |
|---|---|---|
| `--hostname <name>` | the VM name | fnOS **device name** (设备名). Sanitized to `[A-Za-z0-9_-]`, trimmed, max 32 chars; delivered through the VM's SMBIOS serial |
| `--cores <n>` | `4` | vCPU count (1–64) |
| `--memory <size>` | `8Gi` | memory request, e.g. `4Gi`, `16Gi` |
| `--disk-size <size>` | `160Gi` | **system disk**. Cannot be smaller than the golden image (160Gi) — CSI clones cannot shrink. Bigger is fine and cheap |
| `--data <size>` | none | extra **blank** data disk, repeatable; each becomes its own PVC `<vm>-data<N>` |
| `--uninitialized` | off | clone the uninitialized image instead: no admin, no `/vol1`, no SSH, no agent — fnOS's own wizard runs |
| `--from-snapshot <s>` / `--from-pvc <p>` | `fnos-golden-snap-v2` | clone from a different golden snapshot or PVC |

Environment overrides: `KUBECONFIG_VM` (`~/.kube/kubeconfig.vm`), `NS` (`default`),
`SOCKS_PROXY` (`127.0.0.1:1080`; empty = leave routing to ssh), `GOLDEN_SIZE`/`GOLDEN_CORES`/
`GOLDEN_MEMORY`, `GUEST_HOST`/`GUEST_PORT`, `READY_TIMEOUT`, `GUEST_DNS` (`223.5.5.5
119.29.29.29`; empty = leave DHCP DNS alone), `HARBOR_HOST_IP` (`192.168.16.98`; empty =
skip the `/etc/hosts` entry), `HARBOR_HOSTNAME` (`harbor.isuanova.com`), `CUBEROUTER_HOST_IP`
(`192.168.16.202`; empty = skip), `CUBEROUTER_HOSTNAME` (`cuberouter.cn`).

## The two modes, and what the guest looks like afterwards

**Configured (default).** The first-boot agent inside the clone creates the admin account,
sets the device name from the VM's serial, builds the storage space on the image's data
partition (`/vol1`, single disk, level 0), and enables SSH. Roughly 2 minutes, then the VM is
a normal fnOS login at `http://<ip>:5666/` with the default test credential **admin/admin**
(override with `ADMIN_PASSWORD`; never put it in argv — the scripts pass it via `SSHPASS`).
Extra `--data` disks stay **blank**: the agent only logs them (`blank data disks present:
vdb (10.0 GiB)`), they are not added to the storage space. Wire them up in the guest if the
test needs them.

`ready` also pins reachable DNS on the active ethernet profile (`ipv4.ignore-auto-dns=yes`,
`ipv4.dns=$GUEST_DNS`) and reactivates the connection. The layer-2 DHCP lease in this cluster
can carry unreachable Kubernetes DNS (`169.254.25.10`) plus `*.cluster.local` search domains,
which makes every name lookup hang and Docker pulls time out even though routing works. The
NAD's `dns` field does not override the DHCP lease. The same fix is built into
`fnos-firstboot.py` for images baked after it; the current golden snapshots predate that
change, so `ready` is what repairs clones made from them.

`ready` also adds the internal service mappings `192.168.16.98 harbor.isuanova.com` and
`192.168.16.202 cuberouter.cn` to the guest's `/etc/hosts` (idempotently), so the fnOS VM
pulls CubeWork images from Harbor and calls CubeRouter through their internal addresses.
Override them with `HARBOR_HOST_IP` / `HARBOR_HOSTNAME` and `CUBEROUTER_HOST_IP` /
`CUBEROUTER_HOSTNAME`, or set the `*_HOST_IP=` variables empty to skip. The same entries are
built into `fnos-firstboot.py` for future golden images; current snapshots predate them, so
`ready` adds them to new clones. `verify-clone.sh` shows them under `--- hosts`.

**Uninitialized (`--uninitialized`).** No account exists, so there is nothing to log in to and
port 22 is closed; `verify-clone.sh --uninitialized` proves it by reading the pre-login
`appcgi.sysinfo.getHostName` frame over the guest's own web service. Use this mode to
exercise fnOS's real first-run experience (install wizard, account creation, storage setup)
or to test something against a genuinely pristine system. Note the device name is then *not*
applied — whoever completes the wizard names it.

Both modes clone from separate snapshots of the same cleaned disk; clones never share a disk,
a machine id or SSH host keys. Leave the golden chain alone (`fnos-golden-build-root`,
`fnos-golden-base-snap`, `fnos-golden-work` and the snapshots) — `delete` only ever removes
`<name>`, its disks, its network attachment and its IP request.

## Reaching the guest

Through the **standing SOCKS5 proxy at `127.0.0.1:1080`** — the scripts default to it, and
`~/.ssh/config` already has `Host 10.66.* → ProxyJump s113`. Never start a per-VM
`ssh -N -L` forward; if you find one, stop it.

```bash
ssh -o "ProxyCommand=nc -X 5 -x 127.0.0.1:1080 %h %p" admin@<ip>       # sshpass -e for the password
curl --socks5-hostname 127.0.0.1:1080 http://<ip>:5666/                # web UI
```

A browser must be pointed at SOCKS5 `127.0.0.1:1080` too; the `10.66.x` underlay is not
routable from the Mac.

## Working practice

1. **Prefer a clone to a rebuild.** A clone is ~15 s to Running; building the golden image is
   a long procedure in the guide. Only rebuild if the image itself is wrong.
2. **Wait with `ready`, not with `sleep`.** Then `verify-clone.sh <vm>` — on a configured VM it
   prints the hostname, `/etc/device_id`, `/usr/trim/etc/machine_id` **with its checksum**,
   the SSH host key fingerprints, `sshd` state, `/vol1`, the DNS nameservers and device DNS,
   the Harbor `/etc/hosts` entry, and the first-boot log. Two clones with the same machine id
   or the same host key mean the clone is broken, not "probably fine".
3. **Delete what you no longer need** — `./mkfnosvm.sh delete <vm>` — and say what you deleted.
   A 160Gi system disk is a thin COW clone, but it is not free.
4. **Report the evidence, not the intent**: the `create` line (name/IP/size), the `ready` line,
   and the interesting rows of `verify-clone.sh`. Never paste a secret into the transcript.
5. Keep an eye on the guest, not just the pod: `virtctl console <vm>` when something inside
   does not come up.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `--disk-size … is smaller than the image` | CSI clones cannot shrink. Use ≥ the image size (160Gi) |
| `source snapshot … not ready` | The snapshot is still being taken/restored, or the name is wrong (`kubectl get volumesnapshot`) |
| `ready` times out on a configured VM | The agent failed inside the guest: `virtctl console <vm>`, or `GUEST_HOST=<ip> ./verify-clone.sh <vm>` once SSH is up. Check `/var/log/fnos-firstboot.log` |
| `ready --uninitialized` times out | The VM may actually be an initialized clone — run `./verify-clone.sh <vm> --uninitialized`, which says which one it is |
| `SSH never became available` | Wrong mode (an uninitialized VM has no SSH), or the SOCKS proxy is down: `lsof -nP -iTCP:1080 -sTCP:LISTEN` |
| DNS lookups hang / Docker pulls time out with `context deadline exceeded` while gateways and IPs work | `ready` was skipped (or `GUEST_DNS` was empty), so the guest kept the DHCP lease's unreachable `169.254.25.10` DNS. Re-run `./mkfnosvm.sh ready <vm>`. Manually: `sudo nmcli con mod <uuid> ipv4.ignore-auto-dns yes ipv4.dns "223.5.5.5 119.29.29.29" && sudo nmcli con up <uuid>` (`nmcli device reapply` alone did not refresh `resolv.conf`). Verify with `verify-clone.sh` (`--- dns`) and `getent hosts docker.fnnas.com` |
| `harbor.isuanova.com` or `cuberouter.cn` resolves to a public IP, or pulls calls stall | `ready` was skipped (or the matching `*_HOST_IP` was empty), so `/etc/hosts` lacks the internal address. Re-run `./mkfnosvm.sh ready <vm>`; verify with `verify-clone.sh` (`--- hosts` should show `192.168.16.98 harbor.isuanova.com` and `192.168.16.202 cuberouter.cn`) and `getent hosts harbor.isuanova.com cuberouter.cn` |
| `sshpass: At most one of -f, -d, -p or -e` | `-p <port>` was parsed by sshpass instead of ssh — use `-o Port=<port>` |
| Device name came out as `cubework` | `--hostname` had no usable characters, or the VM predates the serial plumbing; the agent falls back to `cubework` |
| `unknown option` / `unknown command` | Run `./mkfnosvm.sh --help`; the header is the reference |

## Do not

- Do not edit the golden PVCs (`fnos-golden-work`, `fnos-golden-build-root`) or their snapshots
  from here — that is the rebuild procedure in `mvp/fnos-golden-image.zh.md` §7.
- Do not put the admin password in argv, a commit, or a tracked file.
- Do not expose port 5666/DSH to the internet, and do not mount `/vol*` roots into a container.
- Do not add `--hostname` / `--data` support by writing YAML by hand: extend `mkfnosvm.sh` if
  something is missing, so the skill and the tool stay the same thing.
