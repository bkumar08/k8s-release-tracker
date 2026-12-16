# Kubernetes Ecosystem — Weekly Releases by Vendor
**Report Period:** Last 7 days (generated December 16, 2026 at 03:21 UTC)

## Weekly Release Summary by Vendor

> **7 breaking change(s) detected** across 10 total releases. Review the sections below for details.
>
> **Qualys Sensor Impact:** 5 release(s) contain changes that may affect sensor connectivity (token/auth, kubeapi, runtime, DaemonSet).

| Vendor | Releases This Week | Breaking Changes | Status |
|--------|-------------------|-----------------|--------|
| Kubernetes (Upstream) | 1 | 0 | OK |
| Amazon EKS | 6 | 4 (Sensor: 3) | **Action needed** |
| Azure AKS | 0 | 0 | No updates |
| Google GKE | 3 | 3 (Sensor: 2) | **Action needed** |
| Red Hat OpenShift | 0 | 0 | No updates |

---

## Kubernetes (Upstream)

**No breaking changes in this period.**

### Releases (1)

| Version | Release Date | Title | Link |
|---------|-------------|-------|------|
| v1.38.0-rc.1 | 2026-12-10 | — | [View](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1) |

---

## Amazon EKS

### Breaking Changes / Deprecations (4)

#### 🔴 v0.26.6

- **Date:** 2026-12-10
- **Severity:** CRITICAL
- **Component:** EKS (eks-anywhere)
- **Details:** [View full release notes](https://github.com/aws/eks-anywhere/releases/tag/v0.26.6)
- **What to watch for:** kube-apiserver, DaemonSet
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver, DaemonSet

#### 🔴 v0.27.1

- **Date:** 2026-12-11
- **Severity:** CRITICAL
- **Component:** EKS (eks-anywhere)
- **Details:** [View full release notes](https://github.com/aws/eks-anywhere/releases/tag/v0.27.1)
- **What to watch for:** kube-apiserver, DaemonSet, not supported
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver, DaemonSet, not supported

#### 🔴 v1.23.4

- **Date:** 2026-12-11
- **Severity:** CRITICAL
- **Component:** EKS (amazon-vpc-cni-k8s)
- **Details:** [View full release notes](https://github.com/aws/amazon-vpc-cni-k8s/releases/tag/v1.23.4)
- **What to watch for:** 401, network policy, CNI
- **Qualys Sensor Impact:** This change may affect sensor connectivity — 401

#### ⚪ Amazon EKS Auto Mode now supports custom CoreDNS configuration

- **Date:** Mon, 14 De
- **Severity:** INFO
- **Component:** EKS
- **Details:** [View full release notes](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-auto-mode-custom-coredns/)
- **What to watch for:** CoreDNS

### Releases (2)

| Version | Release Date | Title | Link |
|---------|-------------|-------|------|
|  | Mon, 14 De | Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge | [View](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/) |
|  | Wed, 09 De | Amazon EKS Cluster Insights now provides CA rotation worker node status | [View](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-cluster-insights-ca-rotation-status/) |

---

## Azure AKS

No releases or updates found in this period.

---

## Google GKE

### Breaking Changes / Deprecations (3)

#### 🔴 December 11, 2026

- **Date:** 2026-12-11
- **Severity:** CRITICAL
- **Component:** GKE
- **Details:** [View full release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_11_2026)
- **What to watch for:** privileged
- **Qualys Sensor Impact:** This change may affect sensor connectivity — privileged

#### 🟠 December 10, 2026

- **Date:** 2026-12-10
- **Severity:** HIGH
- **Component:** GKE
- **Details:** [View full release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_10_2026)
- **What to watch for:** removed, deprecated, removed in, will be removed, no longer available, 403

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
