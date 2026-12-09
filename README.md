<div align="center">

# ☸️ Learn Kubernetes by Actually Building It


ar this repo to save it for later. It also helps other learners find it.**

</div>

---

## 👋 Why this course?

Many Kubernetes tutorials show you commands. This one shows you **why** they work and **what to do when they don't**.

- 🧠 **Simple explanation first:** every concept starts with a real-world analogy before any YAML.
- ⌨️ **You write the YAML:** you build each manifest from scratch instead of copying a finished one.
- 💥 **Break things on purpose:** you see real failures and troubleshoot them the way DevOps engineers do on the job.
- 📂 **Notes for every lesson:** each module has its own guide and the exact manifests from the video, ready for revision.
- 📖 **Official docs included:** each guide links to the `kubernetes.io` pages for that topic, so you can go deeper.
- 💸 **Completely free:** there's no sign-up and no paywall.

## 🎯 Who it's for

| If you are... | You'll get... |
| :-- | :-- |
| 🌱 **New to Kubernetes** | A clear path through the topics, in the right order |
| 🐳 **Comfortable with Docker** | The next step: running containers at scale |
| 👩‍💻 **A developer** | The confidence to deploy your own apps |
| 🎓 **Preparing for interviews, the CKA or the CKAD** | Hands-on practice and notes you can revise from |

**You'll need** basic Docker knowledge and some comfort with the Linux command line. 

---

## 🗺️ Your learning path

**🧱 Setup and basics → 🏷️ Organizing → ⚙️ Workloads → 🌐 Networking → 💾 Storage → 🔧 Configuration and reliability → 📈 Autoscaling → 🔐 Security and scheduling → 🚀 Helm and CRDs**

By the end, you'll be able to:

- ✅ Set up a cluster with KIND, Minikube or Kubeadm
- ✅ Deploy, update and roll back applications without downtime
- ✅ Expose apps with Services, Ingress and the Gateway API
- ✅ Keep data safe with persistent storage
- ✅ Manage configuration and secrets properly
- ✅ Keep apps healthy and scale them automatically
- ✅ Lock down access with RBAC and NetworkPolicies
- ✅ Package apps with Helm and extend Kubernetes with CRDs

---

## 🚀 Start in 2 steps

**1. Get the code. clone it:

```bash
git clone https://github.com/azheraly/kubernetes
cd kubernetes
```

**2. Build your first cluster.** Open **[Module 1](./1-install-kubernetes)**, pick an install option and follow along with the video.

> 💡 **Get the most from it:** watch in order, keep your terminal open, and type the manifests yourself. Typing them is how the syntax sticks.

---




## ✅ Can you answer these?

Try these before and after the course. Each answer is in the module linked next to it.

1. Why isn't a Pod's IP address enough for other apps to rely on? ([Module 15](./15-services-in-kubernetes))
2. What's the difference between `port`, `targetPort` and `nodePort`? ([Module 16](./16-clusterip-nodeport-loadbalancer))
3. Why would you use a Deployment rather than a bare ReplicaSet? ([Module 9](./9-replicaset-vs-deployment))
4. What's the difference between a readiness probe and a liveness probe? ([Module 26](./26-probes-in-kubernetes))
5. What does it mean when a container is `OOMKilled`? ([Module 27](./27-requests-limits-kubernetes))
6. What does a Service do when a Pod behind it is replaced? ([Module 15](./15-services-in-kubernetes))
7. Is a Kubernetes Secret encrypted by default? ([Module 25](./25-secrets-in-kubernetes))
8. Why would you choose a StatefulSet for a database? ([Module 13](./13-statefulsets-in-kubernetes))

---


## 📖 Official documentation

- [Kubernetes documentation](https://kubernetes.io/docs/home/)
- [Kubernetes basics tutorial](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
- [Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl quick reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

---
