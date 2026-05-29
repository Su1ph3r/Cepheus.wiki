# Compliance Crosswalk

Cepheus maps each technique to the CIS Kubernetes Benchmark, NIST SP 800-190, and PCI DSS v4 controls it violates or undermines.

The mapping is a single side-car dict, `_COMPLIANCE_CROSSWALK`, in [technique_db.py](https://github.com/Su1ph3r/Cepheus/blob/main/src/cepheus/engine/technique_db.py). It is kept separate from the technique definitions so the technique DB stays readable and the compliance mapping has one auditable source. `_apply_compliance()` merges it onto each technique's `cis_kubernetes_benchmark`, `nist_800_190`, and `pci_dss` fields at build time.

## Benchmark versions

| Framework | Version referenced |
|---|---|
| CIS Kubernetes Benchmark | v1.10 (2024) |
| NIST SP 800-190 | 2017 publication section numbers (canonical until 800-190r1 publishes) |
| PCI DSS | v4.0.1 |

## The key rule

A technique absent from `_COMPLIANCE_CROSSWALK` carries empty lists. Empty means **not yet enumerated**, never **no control applies**. Treat a blank crosswalk as a gap in the mapping, not as evidence that the finding is out of scope for your controls.

## Where the mappings surface

- **SARIF rule properties** — each rule carries `cis-kubernetes-benchmark`, `nist-800-190`, and `pci-dss` property bags so GitHub Code Scanning and other SARIF consumers can pivot on control IDs. See [Output Formats](Output-Formats).
- **HTML report** — the self-contained report renders the control references alongside each finding.
- **Web viewer** — `web/index.html`, the offline SARIF viewer, shows the crosswalk in the finding detail panel.

## Example mappings

Pulled verbatim from `_COMPLIANCE_CROSSWALK`:

| Technique ID | CIS | NIST 800-190 | PCI DSS |
|---|---|---|---|
| `cap_sys_admin_mount` | 5.2.1, 5.2.6, 5.2.8 | 4.2.4, 4.2.5 | 2.2.5, 7.2.1 |
| `docker_socket_mount` | 5.1.5, 5.2.6 | 4.5.1, 4.5.2 | 6.4.1 |
| `hostpath_mount_root` | 5.2.10, 5.7.2 | 4.2.2, 4.5.4 | 2.2.5 |
| `k8s_service_account` | 5.1.5, 5.1.6 | 4.5.2 | 7.2.1, 8.2.1 |
| `k8s_configmap_secrets` | 5.4.1, 5.4.2 | 4.3.5 | 3.5.1, 8.6.1 |
| `cloud_metadata_ssrf` | 5.7.4 | 4.5.5 | 1.3.1 |
| `env_secret_leak` | 5.4.1 | 4.3.5 | 3.5.1, 8.6.1 |
| `lsm_apparmor_unconfined` | 5.7.2 | 4.2.1 | 2.2.5 |
| `cgroupfs_escape` | 5.2.1, 5.2.6 | 4.2.4, 4.2.5 | 2.2.5 |
| `ebpf_probe_write_user` | 5.2.1 | 4.2.5 | 2.2.5 |

The full set covers the capability family, the mount/device/cgroup family, the socket mounts, the procfs/sysfs paths, the Kubernetes service-account and secrets techniques, the cloud-metadata SSRF, and the LSM-unconfined techniques. Kernel CVEs and most runtime CVEs are not in the crosswalk — per the key rule above, that is an enumeration gap, not an absence of applicable controls.

## Related

- [Technique Catalog](Technique-Catalog) — all 65 techniques and their categories.
- [Output Formats](Output-Formats) — where the SARIF property bags appear in the report.
