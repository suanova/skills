---
name: suanova-cube-vm
description: >-
  Create, wait for, fetch the kubeconfig of, verify, list and delete single-node
  cubestack Kubernetes cluster VMs on the SUANOVA KubeVirt cluster from the
  golden snapshot `cube-base` (Ubuntu 24.04, Kubernetes 1.35.8, Calico,
  CoreDNS + nodelocaldns, local-path, MetalLB with a reserved VIP block,
  Rook-Ceph external mode on production Ceph; no metrics-server or in-cluster
  registry) in ~2 minutes. Use whenever the user asks to create / spin up /
  provision a cube-base VM or a single-node cube cluster ("create a cube vm",
  "create a k8s cluster VM with cube-base", "make me a cube-base cluster",
  "mkcubevm"), optionally with user/password SSH login, to get a cluster's
  kubeconfig, to check readiness, or to delete one. Skip for: building or
  rebuilding the golden image itself, the older k8s-golden image (use
  suanova-k8s-vm), non-k8s VMs, and adding nodes to an existing cluster.
---

# SUANOVA cube-base cluster VM creation

Ground truth is `mkcubevm.sh` and `README.md` in
`/Users/elgnay/workspaces/suanova/infra/cube-base`:

- Script: `/Users/elgnay/workspaces/suanova/infra/cube-base/mkcubevm.sh`
- Docs: `/Users/elgnay/workspaces/suanova/infra/cube-base/README.md`

The golden image is the Ceph RBD `VolumeSnapshot` `default/cube-base`
(source PVC `cube-base-build-rootdisk`, owned by the stopped build VM
`cube-base-build`). Clones are instant copy-on-write PVCs created directly from
it with `dataSource: VolumeSnapshot`. There is no CDI DataVolume layer.

**Do not hand-write the PVC / VirtualMachine / IPAM YAML.** Use
`mkcubevm.sh`; if something is missing, extend the script so the skill and the
tool stay the same thing.

## Quick start

```bash
C=/Users/elgnay/workspaces/suanova/infra/cube-base

"$C/mkcubevm.sh" list
"$C/mkcubevm.sh" create cube-demo              # 4 vCPU / 8Gi / 60Gi / 1 MetalLB VIP / key auth
"$C/mkcubevm.sh" ready  cube-demo              # blocks until first boot finishes (~2 min)
"$C/mkcubevm.sh" kubeconfig cube-demo          # writes ~/.kube/kubeconfig.cube-cube-demo
KC=~/.kube/kubeconfig.cube-cube-demo
kubectl --kubeconfig "$KC" get nodes,pods -A -o wide
```

With SSH password login as well:

```bash
# Create a 0600 file containing only the password (first line); do NOT put the
# password on any command line and do not echo it. E.g. via an editor/stdin:
umask 077; <secure-input> > /tmp/cube-demo.pw; chmod 600 /tmp/cube-demo.pw
"$C/mkcubevm.sh" create cube-demo --password-file /tmp/cube-demo.pw
rm -f /tmp/cube-demo.pw
```

`create` hashes the password and puts only the hash in cloud-init
(`chpasswd`, `ssh_pwauth: true`); the public key remains authorised too. To
change it later: `"$C/mkcubevm.sh" set-password cube-demo --password-file PATH`.
Never print the password, the password file, or `--password-file` contents.

`kubeconfig` writes `~/.kube/kubeconfig.<alias>`, default alias `cube-<vm>`
(so VM `cube-demo` → `~/.kube/kubeconfig.cube-cube-demo`). Override with
`--alias NAME`.

## Options (`create`)

| Option | Default | Meaning |
|---|---|---|
| `--vip-count <n>` | `1` | N contiguous MetalLB VIPs reserved from `dev-ip-pool` via `IPRangeRequest <name>-vips` (1..65536) |
| `--cores <n>` | `4` | vCPU cores |
| `--memory <size>` | `8Gi` | memory request |
| `--disk-size <size>` | `60Gi` | system disk (≥ 60Gi golden image) |
| `--hostname <name>` | VM name | guest hostname / k8s node name |
| `--password-file <path>` | — | optional `chpasswd` password for `ubuntu` (first line; 0600) |

VM names must be lowercase DNS labels (`^[a-z0-9]([-a-z0-9]*[a-z0-9])?$`).

Environment overrides: `KUBECONFIG_VM` (`~/.kube/kubeconfig.vm`), `NS`
(`default`), `GOLDEN_SNAP` (`cube-base`), `GOLDEN_SIZE` (`60Gi`),
`GOLDEN_CORES` (`4`), `GOLDEN_MEMORY` (`8Gi`), `VIP_COUNT` (`1`),
`STORAGE_CLASS` (`ceph-rbd-kubevirt`), `SSH_KEY` (`~/.ssh/id_ed25519.pub`),
`SOCKS_PROXY` (`127.0.0.1:1080`), `READY_TIMEOUT`, `GUEST_PASSWORD_FILE`.

Other commands:

```bash
"$C/mkcubevm.sh" ready <name>
"$C/mkcubevm.sh" kubeconfig <name> [--alias NAME] [--force]
"$C/mkcubevm.sh" set-password <name> --password-file PATH [--user USER]
"$C/mkcubevm.sh" list
"$C/mkcubevm.sh" delete <name>
```

`list` hides `k8s-golden-build`, `cube-base-build` and `fnos-golden*`.

## What happens

1. `create` reserves the MetalLB VIP block first: `IPRangeRequest <name>-vips`
   in `dev-ip-pool` (`allocation.strategy: Auto`, `count: N`), waits for
   `status.phase: Bound`, then creates PVC `<name>-rootdisk` (COW from
   `cube-base`) and VM `<name>` (with owner reference on the VIP request).
   The VM gets its IP from `dev-ip-pool` via cloud-init/networkData and
   `<name>-static` NAD; cloud-init injects
   `/etc/cube-base/instance.env` (`METALLB_POOL=<start>-<end>`,
   `VIP_COUNT=<n>`). Typical VMI Running: **~10 s**.
2. First boot (`cube-base-firstboot.service`) regenerates machine-id and SSH
   host keys, creates a fresh etcd CA/certs and kubeadm PKI, runs `kubeadm
   init` with external host etcd, rewrites kubelet to
   `https://127.0.0.1:6443`, applies baked Calico, CoreDNS, dns-autoscaler,
   nodelocaldns, local-path, MetalLB with the reserved VIP pool, and
   Rook-Ceph external operator + CSI against production Ceph (creates
   `CephConnection`/`ClientProfile`), then six Ceph StorageClasses. Typical:
   **~120–130 s**.
3. Result: one Ready `control-plane` node (v1.35.8, containerd 2.3.5), 18
   Running/Ready pods, 7 StorageClasses (6 Ceph + local-path), CephCluster
   `rook-ceph-external` Connected `HEALTH_OK`, MetalLB pool equal to the
   reserved block. **No metrics-server and no in-cluster registry.**

## Prerequisites

- Infra kubeconfig `~/.kube/kubeconfig.vm` (override `KUBECONFIG_VM`).
- SSH public key `~/.ssh/id_ed25519.pub` (override `SSH_KEY`).
- SOCKS5 tunnel listening on `127.0.0.1:1080` for `ready`/`kubeconfig`/`ssh`
  to guests: the Mac cannot route to `10.66.x`. Standing tunnel:
  `ssh -N -D 127.0.0.1:1080 s113`; check with
  `lsof -nP -iTCP:1080 -sTCP:LISTEN`. Do not start per-VM `ssh -L` forwarders.
- Snapshot `default/cube-base` must be `readyToUse: true`:
  `kubectl --kubeconfig ~/.kube/kubeconfig.vm -n default get volumesnapshot cube-base`.

## Verify and report

After `ready` and `kubeconfig`, run and report the evidence:

```bash
kubectl --kubeconfig "$KC" get nodes -o wide
kubectl --kubeconfig "$KC" get pods -A -o wide
kubectl --kubeconfig "$KC" get sc
kubectl --kubeconfig "$KC" -n rook-ceph get cephcluster
kubectl --kubeconfig "$KC" -n metallb-system get ipaddresspool,l2advertisement
```

Expected: one `Ready` `control-plane` node; 18 pods Ready (calico-node,
calico-kube-controllers, coredns, dns-autoscaler, kube-apiserver/
controller-manager/scheduler/proxy, nodelocaldns, local-path-provisioner,
Metallb controller + speaker, ceph-csi-controller-manager, rook-ceph-operator,
RBD/CephFS controller plugins 5/5 and node plugins 2/2); 7 StorageClasses;
`CephCluster rook-ceph-external` Connected/HEALTH_OK; `IPAddressPool primary`
matching the reserved VIP range. Confirm with the script output lines:
`vm=… hostname=… ip=… vips=… vm-running=…s`, `ready elapsed=…s`, kubeconfig
path, `nodes=1`.

For password auth, verify without printing the password, e.g. with `sshpass`
using an env var from the 0600 file and `PubkeyAuthentication=no`:

```bash
SSHPASS="$(cat /tmp/cube-demo.pw)" sshpass -e ssh -o PubkeyAuthentication=no \
  -o PreferredAuthentications=password -J s113 ubuntu@<ip> 'id -un; hostname'
```

## Working practice

1. Run `mkcubevm.sh list` first to avoid a name collision. Pick a descriptive
   lowercase name if the user did not give one (e.g. `cube-demo`), or use the
   name they gave.
2. Call `create`, then `ready`, then `kubeconfig`, then show the verification.
   Never print kubeconfig contents, secret files, or `/etc/cube-base-golden`
   contents.
3. If the user no longer needs the test cluster, delete it with
   `mkcubevm.sh delete <name>` after confirming the exact VM name, and say what
   was deleted. `delete` removes the VM, PVCs labelled `app=<name>`, NAD
   `<name>-static`, IPRequest `<name>-ip` and IPRangeRequest `<name>-vips`; it
   does **not** remove `~/.kube/kubeconfig.<alias>` — mention the local
   kubeconfig was kept, or remove it if the user asks/agrees.
4. The snapshot contains baked production external-Ceph credentials under
   `/etc/cube-base-golden` (0700 root, files 0600). Treat `cube-base` and its
   clones as sensitive; never print those files.

## Do not

- Do not modify, delete or re-snapshot `cube-base` or the build VM/PVC
  (`cube-base-build`, `cube-base-build-rootdisk`) without a rebuild decision;
  the build VM stays stopped.
- Do not touch the existing k8s golden image: `k8s-golden-snap-v4`,
  `k8s-golden-build`, `k8s-golden-build-rootdisk`.
- Do not pass passwords on command lines, echo them, commit them, or leave
  password files behind (create 0600, pass `--password-file`, remove after).
- Do not hand-write VM/PVC/IPAM YAML or bypass `mkcubevm.sh`; extend the script.
- Do not run `delete` without confirming the exact VM name — it removes the
  VM's disks.
- Do not print or commit kubeconfigs (they contain admin client keys).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `golden snapshot cube-base not ready` | Snapshot still restoring or wrong name: `kubectl --kubeconfig ~/.kube/kubeconfig.vm -n default get volumesnapshot` |
| `IPRangeRequest <name>-vips not bound` | `dev-ip-pool` exhausted or IPAM controller down: check `kubectl --kubeconfig ~/.kube/kubeconfig.vm get iprangerequests -A` and IPAM pods |
| `VM <name> already exists` / `IPRangeRequest… already exists` | Choose a different lowercase name; use `list` first |
| `SSH public key not found` | Create a key or pass `SSH_KEY=/path/to/key.pub` |
| `ready` fails with `guest: …` log tail | First boot failed inside the VM; inspect `virtctl console <vm>` and `/var/log/cube-base-firstboot.log`. `Restart=no`, so fix/recreate rather than waiting |
| `ready` times out | SOCKS tunnel down, cloud-init still running, or guest not reachable: check `lsof -nP -iTCP:1080 -sTCP:LISTEN`, `mkcubevm.sh list`, `kubectl … describe vmi/<name>` |
| `vm did not reach Running` / Pending | IP pool or KubeVirt scheduling problem: `kubectl --kubeconfig ~/.kube/kubeconfig.vm -n default describe vmi/<name>` |
| `kubeconfig` says nothing listening at 1080 | Start `ssh -N -D 127.0.0.1:1080 s113`, then re-run `mkcubevm.sh kubeconfig <name>` |
| Password SSH login refused | Ensure `create` got `--password-file` (or re-run `set-password`); verify `ssh_pwauth: true` in cloud-init, and use `PubkeyAuthentication=no` when testing password auth |
| Reboot seems hung | With an active Ceph RBD mount the guest shutdown can stall ~7m46s and then hang in reboot (libceph `-101`); force VM off/on (`kubectl patch vm <name>` runStrategy Halted→Always) and delete the stale RBD pod. Without RBD workloads `systemctl reboot` takes ~100 s (one container scope hits the 90 s stop timeout) then all pods return Ready |
| MetalLB service has no external IP | Check `/etc/cube-base/instance.env` pool and `IPAddressPool primary` equals the reserved block; check speaker tolerations/controller placement |
| `invalid VM name` | Names must match `^[a-z0-9]([-a-z0-9]*[a-z0-9])?$` |
| `list` hides a VM | `list` intentionally hides `k8s-golden-build`, `cube-base-build`, `fnos-golden*`; query `kubectl get vm` directly |
