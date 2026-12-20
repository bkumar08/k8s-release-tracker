# Kubernetes Ecosystem — Weekly Releases by Vendor
**Report Period:** Last 7 days (generated December 20, 2026 at 13:57 UTC)

## Weekly Release Summary by Vendor

> **3 breaking change(s) detected** across 5 total releases. Review the sections below for details.
>
> **Qualys Sensor Impact:** 1 release(s) contain changes that may affect sensor connectivity (token/auth, kubeapi, runtime, DaemonSet).

| Vendor | Releases This Week | Breaking Changes | Status |
|--------|-------------------|-----------------|--------|
| Kubernetes (Upstream) | 1 | 0 | OK |
| Amazon EKS | 2 | 1 | **Action needed** |
| Azure AKS | 0 | 0 | No updates |
| Google GKE | 2 | 2 (Sensor: 1) | **Action needed** |
| Red Hat OpenShift | 0 | 0 | No updates |

---

## Kubernetes (Upstream)

**No breaking changes in this period.**

### Releases (1)

| Version | Release Date | Title | Link |
|---------|-------------|-------|------|
| v1.38.0 | 2026-12-16 | — | [View](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0) |

---

## Amazon EKS

### Breaking Changes / Deprecations (1)

#### ⚪ Amazon EKS Auto Mode now supports custom CoreDNS configuration

- **Date:** Mon, 14 De
- **Severity:** INFO
- **Component:** EKS
- **Details:** [View full release notes](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-auto-mode-custom-coredns/)
- **What to watch for:** CoreDNS

### Releases (1)

| Version | Release Date | Title | Link |
|---------|-------------|-------|------|
|  | Mon, 14 De | Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge | [View](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/) |

---

## Azure AKS

No releases or updates found in this period.

---

## Google GKE

### Breaking Changes / Deprecations (2)

#### 🔴 December 16, 2026

- **Date:** 2026-12-16
- **Severity:** CRITICAL
- **Component:** GKE
- **Details:** [View full release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_16_2026)
- **What to watch for:** deprecated, no longer available, 403

#### 🟡 December 15, 2026

- **Date:** 2026-12-15
- **Severity:** MEDIUM
- **Component:** GKE
- **Details:** [View full release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_15_2026)
- **What to watch for:** DaemonSet, hostNetwork, mount, fuse
- **Qualys Sensor Impact:** This change may affect sensor connectivity — DaemonSet, hostNetwork, mount, fuse

---

## Red Hat OpenShift

No releases or updates found in this period.

---

*This report is auto-generated daily by [k8s-release-tracker](https://github.com/bkumar08/k8s-release-tracker). Breaking changes are detected via keyword matching in release notes.*
