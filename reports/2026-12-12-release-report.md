# Kubernetes Ecosystem — Weekly Releases by Vendor
**Report Period:** Last 7 days (generated December 12, 2026 at 01:00 UTC)

## Weekly Release Summary by Vendor

> **14 breaking change(s) detected** across 19 total releases. Review the sections below for details.
>
> **Qualys Sensor Impact:** 12 release(s) contain changes that may affect sensor connectivity (token/auth, kubeapi, runtime, DaemonSet).

| Vendor | Releases This Week | Breaking Changes | Status |
|--------|-------------------|-----------------|--------|
| Kubernetes (Upstream) | 4 | 0 | OK |
| Amazon EKS | 11 | 10 (Sensor: 10) | **Action needed** |
| Azure AKS | 0 | 0 | No updates |
| Google GKE | 3 | 3 (Sensor: 1) | **Action needed** |
| Red Hat OpenShift | 1 | 1 (Sensor: 1) | **Action needed** |

---

## Kubernetes (Upstream)

**No breaking changes in this period.**

### Releases (4)

| Version | Release Date | Title | Link |
|---------|-------------|-------|------|
| v1.37.4 | 2026-12-09 | — | [View](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.4) |
| v1.36.8 | 2026-12-09 | — | [View](https://github.com/kubernetes/kubernetes/releases/tag/v1.36.8) |
| v1.35.12 | 2026-12-09 | — | [View](https://github.com/kubernetes/kubernetes/releases/tag/v1.35.12) |
| v1.38.0-rc.1 | 2026-12-10 | — | [View](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1) |

---

## Amazon EKS

### Breaking Changes / Deprecations (10)

#### 🔴 EKS Distro v1-31-eks-53 Release (v1-31-eks-53)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-31-eks-53)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

#### 🔴 EKS Distro v1-32-eks-46 Release (v1-32-eks-46)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-32-eks-46)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

#### 🔴 EKS Distro v1-33-eks-36 Release (v1-33-eks-36)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-33-eks-36)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

#### 🔴 EKS Distro v1-34-eks-27 Release (v1-34-eks-27)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-34-eks-27)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

#### 🔴 EKS Distro v1-35-eks-18 Release (v1-35-eks-18)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-35-eks-18)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

#### 🔴 EKS Distro v1-36-eks-12 Release (v1-36-eks-12)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-36-eks-12)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

#### 🔴 EKS Distro v1-37-eks-6 Release (v1-37-eks-6)

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** EKS (eks-distro)
- **Details:** [View full release notes](https://github.com/aws/eks-distro/releases/tag/v1-37-eks-6)
- **What to watch for:** kube-apiserver, CoreDNS, kube-proxy
- **Qualys Sensor Impact:** This change may affect sensor connectivity — kube-apiserver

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

### Releases (1)

| Version | Release Date | Title | Link |
|---------|-------------|-------|------|
|  | Wed, 09 De | Amazon EKS Cluster Insights now provides CA rotation worker node status | [View](https://aws.amazon.com/about-aws/whats-new/2026/12/eks-cluster-insights-ca-rotation-status/) |

---

## Azure AKS

No releases or updates found in this period.

---

## Google GKE

### Breaking Changes / Deprecations (3)

#### 🔴 December 08, 2026

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** GKE
- **Details:** [View full release notes](https://docs.cloud.google.com/kubernetes-engine/docs/release-notes#December_08_2026)
- **What to watch for:** removed, deprecated, no longer available, 403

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

---

## Red Hat OpenShift

### Breaking Changes / Deprecations (1)

#### 🔴 5.1.0-okd-scos.ec.8

- **Date:** 2026-12-08
- **Severity:** CRITICAL
- **Component:** OpenShift (okd)
- **Details:** [View full release notes](https://github.com/okd-project/okd/releases/tag/5.1.0-okd-scos.ec.8)
- **What to watch for:** authentication, 401, 403, kube-apiserver, RBAC, snapshot, snapshotter, CoreDNS, kube-proxy, CNI
- **Qualys Sensor Impact:** This change may affect sensor connectivity — 401, kube-apiserver, snapshotter

---

*This report is auto-generated daily by [k8s-release-tracker](https://github.com/bkumar08/k8s-release-tracker). Breaking changes are detected via keyword matching in release notes.*
