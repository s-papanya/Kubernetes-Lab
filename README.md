# Kubernetes Lab

![Status](https://img.shields.io/badge/Status-Ongoing-6366f1?style=flat-square)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Learning-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Labs-2496ED?style=flat-square&logo=docker&logoColor=white)

A personal hands-on learning project focused on building, operating, securing, and troubleshooting Kubernetes clusters through production-inspired infrastructure scenarios.

## Learning Progress

> Progress is updated manually as labs are implemented, tested, and documented. Unchecked items are planned learning objectives, not completed achievements.

**Current focus:** Kubernetes fundamentals and local cluster setup.

| Learning area | Progress |
| --- | --- |
| Cluster fundamentals | Not yet recorded |
| Application deployment | Not yet recorded |
| Networking and storage | Not yet recorded |
| Reliability and observability | Not yet recorded |
| Security and automation | Not yet recorded |

### 01 — Cluster fundamentals
- [ ] Kubernetes architecture and core components
- [ ] Set up a local cluster using kind or minikube
- [ ] kubectl, Pods, Namespaces and Labels
- [ ] Container images and registries

### 02 — Application deployment
- [ ] Deployments and ReplicaSets
- [ ] ConfigMaps and Secrets
- [ ] Resource requests and limits
- [ ] Rolling updates and rollbacks
- [ ] Helm charts

### 03 — Networking and storage
- [ ] ClusterIP, NodePort and LoadBalancer Services
- [ ] Ingress and TLS
- [ ] DNS and service discovery
- [ ] PersistentVolumes and PersistentVolumeClaims
- [ ] StatefulSets

### 04 — Reliability and observability
- [ ] Liveness, readiness and startup probes
- [ ] Horizontal Pod Autoscaling
- [ ] Troubleshoot CrashLoopBackOff and Pending Pods
- [ ] Troubleshoot service connectivity and DNS
- [ ] Monitoring with Prometheus and Grafana

### 05 — Security and automation
- [ ] RBAC and service accounts
- [ ] Network Policies with a compatible CNI
- [ ] Pod Security Standards
- [ ] Container image vulnerability scanning
- [ ] GitOps deployment with Argo CD

## Production-inspired capstone

Planned scenario: deploy a multi-tier application in a local cluster, separate development and staging workloads, configure networking, persistent storage, monitoring and access controls, then simulate failures and document recovery procedures.

## Lab Journal

| Date | Lab / Scenario | Status | Notes |
| --- | --- | --- | --- |
| — | Local cluster setup | Planned | — |

## Documentation approach

Each lab will capture the scenario, architecture, prerequisites, manifests, deployment steps, verification, troubleshooting, cleanup and lessons learned.

Planned repository structure:

```text
labs/
  fundamentals/
  deployments/
  networking/
  storage/
  observability/
  security/
manifests/
architecture/
docs/
```

## Learning Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [kind](https://kind.sigs.k8s.io/)
- [Helm Documentation](https://helm.sh/docs/)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/)

## Scope

This is a learning environment inspired by real production systems, not an actual production deployment. Experiments should run in isolated clusters, with cloud resources cleaned up when no longer needed.

---

Part of my hands-on engineering portfolio: [Penetration Labs](https://github.com/s-papanya/Penetration-Labs) · [GitHub Profile](https://github.com/s-papanya)
