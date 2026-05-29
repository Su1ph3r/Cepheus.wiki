# Technique Catalog

The 65 container-escape techniques Cepheus matches against a posture, grouped by the six categories in [technique_db.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/engine/technique_db.py).

Category counts: Capability 9, Mount 15, Kernel 17, Runtime 14, Combinatorial 6, Information disclosure 4 — total 65.

Every row is taken from `_raw_techniques()`. IDs, names, and severities are verbatim; the note condenses each technique's `description` / `_IMPACT` entry. For the compliance and MITRE ATT&CK mappings see [Compliance Crosswalk](Compliance-Crosswalk); for how matches become scored chains see [Scoring and Configuration](Scoring-and-Configuration).

## Capability (9)

Techniques that turn into host access when a Linux capability is present in `capabilities.effective`.

| ID | Name | Severity | Note |
|---|---|---|---|
| `cap_sys_admin_mount` | Mount host filesystem via CAP_SYS_ADMIN | CRITICAL | Mount the host block device for full read/write of the host filesystem. |
| `cap_sys_admin_cgroup_escape` | cgroup release_agent escape | CRITICAL | Abuse cgroup v1 `release_agent` to run commands on the host when a cgroup empties. |
| `cap_sys_admin_bpf` | eBPF-based escape | CRITICAL | Load eBPF programs that read/write arbitrary kernel memory. Needs kernel >= 4.18. |
| `cap_sys_ptrace` | Ptrace host processes | HIGH | With a shared PID namespace, attach to host processes and inject code. |
| `cap_dac_read_search` | Read arbitrary host files | HIGH | Bypass file/directory read checks to read any file, including host secrets. |
| `cap_dac_override` | Write arbitrary host files | HIGH | Bypass write checks; only an escape primitive when host files are already visible. |
| `cap_net_admin` | Network namespace manipulation | MEDIUM | Reconfigure interfaces and routing; enables ARP spoofing in the netns. |
| `cap_sys_rawio` | Raw I/O to host devices | CRITICAL | Raw I/O port and device access for low-level host compromise. |
| `ebpf_probe_write_user` | bpf_probe_write_user kernel manipulation | CRITICAL | CAP_BPF/CAP_SYS_ADMIN + `bpf_probe_write_user` writes process memory. Kernel >= 4.17. |

## Mount (15)

Sensitive mounts, sockets, and writable kernel-interface paths exposed into the container.

| ID | Name | Severity | Note |
|---|---|---|---|
| `docker_socket_mount` | Docker socket mounted — host command exec | CRITICAL | Reachable `/var/run/docker.sock` gives full Docker API access and trivial escape. |
| `procfs_core_pattern` | Write to /proc/sys/kernel/core_pattern | CRITICAL | Writable `core_pattern` + CAP_SYS_ADMIN runs a pipe handler on the host on core dump. |
| `procfs_sysrq` | /proc/sysrq-trigger abuse | HIGH | Writable sysrq-trigger + CAP_SYS_ADMIN crashes/reboots the host kernel (DoS). |
| `sysfs_hugepages` | sysfs writeback exploitation | HIGH | Writable `/sys` + CAP_SYS_ADMIN tampers kernel parameters such as hugepages. |
| `hostpath_mount_etc` | Writable host /etc mount | CRITICAL | Host `/etc` mounted writable; edit passwd/shadow/cron for persistent node root. |
| `hostpath_mount_root` | Writable host / mount | CRITICAL | Host root filesystem mounted writable — unrestricted host access. |
| `cgroupfs_escape` | Writable cgroup filesystem | HIGH | Writable cgroup v1 fs lets you set `release_agent` and run host commands. |
| `devfs_access` | Access to /dev host devices | CRITICAL | Privileged container has full `/dev`, enabling raw disk read/write. |
| `containerd_sock_mount` | Containerd socket access | CRITICAL | Reachable containerd socket allows direct containerd API control of the host. |
| `crio_sock_mount` | CRI-O socket access | CRITICAL | Reachable CRI-O socket allows direct CRI API control of the node. |
| `systemd_cgroup_injection` | Systemd unit injection via writable cgroup v1 | CRITICAL | Writable cgroup v1 + CAP_SYS_ADMIN runs a transient systemd unit on the host. |
| `tmpfs_shm_cross_container` | Shared /dev/shm cross-container data exfil | MEDIUM | Shared writable `/dev/shm` (hostIPC/shared IPC) enables cross-container exfil. |
| `proc_fd_symlink_traversal` | /proc/self/fd symlink to host | HIGH | `/proc/self/fd` symlinks point outside the container; needs a DAC-bypass cap. |
| `device_mapper_access` | Device-mapper direct access | HIGH | Device-mapper + CAP_SYS_ADMIN remaps block devices to reach host storage. |
| `vm_param_manipulation` | /proc/sys/vm parameter manipulation | MEDIUM | Writable `/proc/sys/vm` + CAP_SYS_ADMIN tampers memory-management parameters. |

## Kernel (17)

Kernel-version- and runtime-version-pinned CVEs. Kernel-only matches are confidence-capped (see [Scoring and Configuration](Scoring-and-Configuration)).

| ID | Name | Severity | Note |
|---|---|---|---|
| `cve_2022_0185` | FSConfig heap overflow | CRITICAL | CVE-2022-0185. `legacy_parse_param` heap overflow via user namespaces. Kernel 5.1.0–5.16.2. |
| `cve_2022_0847` | DirtyPipe | CRITICAL | CVE-2022-0847. Overwrite read-only files for escalation/escape. Kernel 5.8.0–5.16.11. |
| `cve_2021_22555` | Netfilter heap OOB write | CRITICAL | CVE-2021-22555. Netfilter `IPT_SO_SET_REPLACE` OOB write. Kernel 2.6.19–5.12.0. |
| `cve_2022_2588` | route4 use-after-free | CRITICAL | CVE-2022-2588. `cls_route` UAF. Kernel <= 5.19.2. |
| `cve_2023_0386` | OverlayFS privilege escalation | CRITICAL | CVE-2023-0386. setuid copy-up from nosuid mounts. Kernel 5.11.0–6.2.0. |
| `cve_2023_32233` | nf_tables use-after-free | CRITICAL | CVE-2023-32233. nf_tables batch UAF → kernel code exec. Kernel <= 6.4.0. |
| `cve_2024_1086` | nf_tables double-free | CRITICAL | CVE-2024-1086. nf_tables verdict double-free. Kernel 3.15.0–6.8.0. |
| `cve_2021_31440` | eBPF verifier bypass | HIGH | CVE-2021-31440. Verifier bounds flaw + CAP_BPF/CAP_SYS_ADMIN. Kernel 5.7.0–5.12.0. |
| `cve_2022_23222` | eBPF type confusion | HIGH | CVE-2022-23222. BPF verifier type confusion + CAP_BPF. Kernel 5.8.0–5.16.0. |
| `cve_2024_21626` | runc process.cwd container breakout | CRITICAL | CVE-2024-21626 (Leaky Vessels). runc fd leak via `/proc/self/fd`. runc <= 1.1.11. |
| `cve_2024_53104` | USB Video Class OOB write | HIGH | CVE-2024-53104. UVC driver OOB write → local privesc. Kernel <= 6.12.0. |
| `cve_2025_21756` | vsock use-after-free | CRITICAL | CVE-2025-21756. vsock transport UAF → kernel code exec. Kernel <= 6.14.0. |
| `cve_2025_31133` | runc Masked Path Race | HIGH | CVE-2025-31133. `/dev/null` symlink race bind-mounts attacker target. runc <= 1.2.7. |
| `cve_2025_52565` | runc /dev/console Race | HIGH | CVE-2025-52565. `/dev/console` bind-mount symlink redirect. runc <= 1.2.7. |
| `cve_2025_52881` | runc procfs Write Redirect | HIGH | CVE-2025-52881. Redirect runc writes to `/proc` targets. runc <= 1.2.7. |
| `cve_2024_23651` | BuildKit Cache Race | CRITICAL | CVE-2024-23651. Build-time cache-mount TOCTOU → host root. Needs a build daemon. |
| `cve_2024_23652` | BuildKit Path Traversal | CRITICAL | CVE-2024-23652. Build-time path traversal → arbitrary host file deletion. |

## Runtime (14)

Orchestrator, runtime-API, LSM-posture, and product-specific CVE techniques.

| ID | Name | Severity | Note |
|---|---|---|---|
| `k8s_service_account` | K8s SA token privilege escalation | HIGH | Mounted SA token used against the API server for lateral movement. |
| `k8s_kubelet_api` | Direct kubelet API access | HIGH | Unauthenticated kubelet API (10250) runs commands in any pod on the node. |
| `k8s_etcd_access` | Direct etcd access | CRITICAL | TCP-reachable etcd (2379) exposes all cluster secrets and state. |
| `docker_api_unauth` | Unauthenticated Docker remote API | CRITICAL | Exposed Docker API → full control of every container and the host. |
| `containerd_shim_escape` | containerd shim vulnerability | HIGH | Reachable containerd/shim socket + unpatched containerd (e.g. CVE-2020-15257). |
| `runc_cve_2019_5736` | runc overwrite (/proc/self/exe) | CRITICAL | CVE-2019-5736. Overwrite host runc via `/proc/self/exe`. runc <= 1.0.0-rc6. |
| `cloud_metadata_ssrf` | Cloud metadata service access | HIGH | Reachable `169.254.169.254` exposes instance IAM credentials. |
| `lsm_apparmor_unconfined` | AppArmor unconfined profile | HIGH | No AppArmor confinement removes the MAC layer that blunts escapes. |
| `lsm_selinux_unconfined` | SELinux disabled/unconfined | LOW | SELinux off/unconfined — host-posture context that amplifies other primitives. |
| `k8s_node_proxy` | Kubelet node proxy abuse | HIGH | Kubelet proxy + SA token forwards traffic to other pods/services on the node. |
| `cve_2025_23266` | NVIDIAScape OCI Hook Escape | CRITICAL | CVE-2025-23266. LD_PRELOAD abuse of NVIDIA toolkit OCI hook. Toolkit <= 1.17.7. |
| `cve_2024_0132` | NVIDIA Container Toolkit Escape | CRITICAL | CVE-2024-0132. Crafted image abuses NVIDIA toolkit for host access. Toolkit <= 1.16.1. |
| `cve_2025_1974` | IngressNightmare Admission Webhook RCE | CRITICAL | CVE-2025-1974. Unauthenticated RCE in ingress-nginx admission webhook. |
| `cve_2025_9074` | Docker Desktop Container Escape | CRITICAL | CVE-2025-9074. Docker Desktop (Windows/macOS) escape to the host. |

## Combinatorial (6)

Multi-prerequisite techniques representing known-useful combinations. The chainer also synthesizes dynamic two-step chains separately — see [Scoring and Configuration](Scoring-and-Configuration).

| ID | Name | Severity | Note |
|---|---|---|---|
| `cap_sys_admin_no_seccomp` | SYS_ADMIN + no seccomp — multiple paths | CRITICAL | CAP_SYS_ADMIN with seccomp disabled opens mount/cgroup/BPF escape paths. |
| `privileged_docker_sock` | Privileged + docker.sock — trivial escape | CRITICAL | Privileged container plus Docker socket — near-guaranteed host takeover. |
| `cap_net_raw_metadata` | NET_RAW + metadata access — credential theft | HIGH | CAP_NET_RAW + reachable metadata enables ARP spoofing to steal cloud creds. |
| `writable_proc_privileged` | Writable procfs + privileged — kernel manipulation | CRITICAL | Privileged + writable `core_pattern` enables host code execution. |
| `user_ns_kernel_exploit` | User namespace + kernel CVE — unprivileged exploit | HIGH | User namespaces + a vulnerable kernel (<= 5.16.11) → unprivileged escape. |
| `cap_sys_admin_apparmor_unconfined` | SYS_ADMIN + no AppArmor — unrestricted | CRITICAL | CAP_SYS_ADMIN without AppArmor removes the last safety net. |

## Information disclosure (4)

Credential and secret exposure. These seed natural two-step chains into escalation techniques.

| ID | Name | Severity | Note |
|---|---|---|---|
| `env_secret_leak` | Secrets in environment variables | MEDIUM | Secret-pattern env vars readable by any process in the container. |
| `cloud_metadata_creds` | Cloud instance credentials via metadata | HIGH | Metadata service exposes IAM credentials and instance identity tokens. |
| `k8s_configmap_secrets` | K8s secrets mounted as volumes | MEDIUM | SA token reads Kubernetes secrets/configmaps via the API server. |
| `docker_env_inspection` | Container env leakage via Docker API | MEDIUM | Docker API access inspects other containers' environment variables. |
