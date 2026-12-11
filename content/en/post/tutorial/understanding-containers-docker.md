---
title: "Container Basics: From LXC to Docker to Kubernetes"
slug: understanding-containers-docker
date: 2026-07-15
description: From Linux Containers through Docker to Kubernetes — the core ideas behind containerisation, how the technology evolved, and when each layer is the right tool.
tags:
  - docker
  - containers
  - linux
  - devops
categories:
  - tutorial
---

## Why containers?

Software development has one perennial complaint: "it works on my machine — why does it break on yours?" Mismatched environments, conflicting dependencies and differences between operating systems are the usual culprits.

The traditional answer is the virtual machine, which emulates a complete operating system. That works, but it is heavy: every VM carries its own kernel and a full OS, so it consumes a lot of resources and takes a long time to boot. Containers offer a lighter alternative.

## The foundation: Linux Containers (LXC)

Linux Containers is operating-system-level virtualisation. It does not emulate hardware or run a separate kernel; instead it uses features the Linux kernel already provides to isolate processes and manage resources.

### How it works

- Namespaces: each container gets its own view of the system — its own filesystem, network stack, process ID space and user IDs — so processes inside believe they own the machine.

- Cgroups (control groups): limits and monitors each container's CPU, memory and disk I/O, which stops one container from starving the host.

### Containers versus virtual machines

| Property    | Virtual machine (VM)                  | Container (LXC/Docker)     |
| :---------- | :------------------------------------ | :------------------------- |
| Kernel      | Each VM has its own kernel            | Shares the host kernel     |
| Boot time   | Minutes (loads a full OS)             | Seconds (starts a process) |
| Image size  | Gigabytes (includes the OS)           | Megabytes to a few hundred MB |
| Isolation   | Complete (hardware level)             | Process level              |
| Overhead    | High (every VM pays for its own OS)   | Low (runs on the kernel directly) |

VMs are the right choice when you need full isolation or a different OS kernel (running Windows and Linux side by side, for instance). Containers suit lightweight, fast-moving deployments.

### Where LXC fits

- Development and testing: spin up isolated test environments quickly
- Service deployment: run several isolated service instances on one machine
- Lightweight virtualisation: replace VMs to cut resource overhead

## The evolution: Docker

Docker is the point where containers went mainstream. It started on top of LXC and later grew its own runtime (containerd / runc); the core idea stayed the same, but Docker did several things that mattered:

1. Images: the application and all its dependencies are packed into one immutable unit built on a layered filesystem (UnionFS), which allows incremental builds.
2. Docker Hub: a public image registry that made sharing and reuse practical.
3. The Dockerfile: a declarative definition of how an image is built — the plainest possible form of infrastructure as code.
4. A simple CLI: `docker build`, `docker run` and `docker pull` cover a whole cycle, lowering the barrier by an order of magnitude compared with VMs.

### A Dockerfile example

```dockerfile
FROM node:18
WORKDIR /usr/src/app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]
```

A handful of declarations defines a reproducible, portable runtime. On any machine with Docker installed, `docker build -t my-app .` followed by `docker run -p 3000:3000 my-app` runs the app in exactly the same way.

### Docker in the development workflow

In practice Docker serves development as much as deployment. With VS Code's **Dev Containers** extension you can write and debug code inside the container:

1. Create a `.devcontainer/devcontainer.json` configuration file
2. VS Code builds the container from the Dockerfile automatically
3. Editing, terminal work and debugging all happen inside the container
4. The host only needs Docker — no Node.js, Python or other runtime has to be installed

Paired with Docker Compose, one command brings up a multi-service environment (application plus database plus cache), which suits microservice development and teamwork.

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/usr/src/app
    environment:
      - NODE_ENV=development
```

### What Docker gives you

- Consistent environments: the artifact and its runtime ship together, so "works on my machine" disappears at the root.
- Fast startup: seconds instead of minutes, an order of magnitude faster than a VM — the difference is especially visible in CI.
- Resource efficiency: without a full OS to carry, one physical machine can host dozens or even hundreds of containers.
- Ecosystem: Docker Hub holds millions of ready-made images, so you rarely build a base image yourself.

## Orchestration: Kubernetes

Managing a few containers by hand is fine. Once you have dozens or hundreds to deploy, scale, update and monitor, Docker alone stops being enough — you need an orchestration platform, which is where Kubernetes comes in.

Kubernetes (K8s) is an open-source container orchestration platform. The problems it solves:

- Automated deployment and rollback: you declare the desired state and K8s drives the actual state towards it.
- Service discovery and load balancing: it assigns IPs and DNS names automatically and spreads traffic across healthy replicas.
- Autoscaling: replica counts follow CPU, memory or custom metrics.
- Self-healing: crashed containers restart, and pods move to another node when a node fails.
- Storage orchestration: local disks and cloud volumes mount through one abstraction.

### Core concepts

- Pod: the smallest schedulable unit; a pod holds one or more containers that share a network and storage.
- Deployment: declarative updates and scaling for a set of pods.
- Service: a stable network entry point and load balancer in front of a group of pods, hiding their recreation and movement.
- ConfigMap / Secret: configuration and sensitive values pulled out of the image, which is what lets one image run in different environments.

## The full evolution path

> Virtual machines (VM)
> └─ Pain point: too heavy, slow to boot, wasteful of resources
> │
> ▼
> LXC (Linux Containers)
> └─ Breakthrough: shared kernel, process isolation, second-level startup
> └─ Pain point: awkward to use, no image management
> │
> ▼
> Docker
> └─ Breakthrough: image mechanism, Dockerfile, Docker Hub, simple CLI
> └─ Pain point: single-host management, orchestration at scale is hard
> │
> ▼
> Kubernetes (K8s)
> └─ Breakthrough: orchestration, autoscaling, service discovery, self-healing
> │
> ▼
> Cloud-native ecosystem (Helm, Istio, Prometheus, Knative...)

## Which one to use

- Personal projects and single-host deployments → Docker is enough.
- Standardising a team's development environment → Docker plus Dev Containers.
- Multiple services or microservices → Docker Compose, to orchestrate dependencies and startup order between several containers.
- Production and large clusters → Kubernetes.
- Needing different OS kernels (Windows and Linux at once) → only a VM will do, since containers share the host kernel.

## Conclusion

From LXC to Docker to Kubernetes, the three layers answer three different questions: LXC proved that OS-level virtualisation was feasible, Docker made it something developers wanted to use, and Kubernetes scaled it to clusters. Seeing the three as levels of one idea helps more than memorising each layer's commands.

The dividing line for adoption is clear: if managing a container by hand is no burden, you do not need Kubernetes. K8s starts earning its place when you find yourself writing scripts to answer "which container died" and "how do I scale the new replica". Crossing that line early buys you a control plane and a pile of YAML to learn.

If you want to get hands-on, start by writing a Dockerfile that packages your own application — the container mindset only grows out of actually building an image.

## References

- [Git Development Workflow: VS Code and Docker Integration](../git/git-workflow-vscode-docker.md): a development workflow inside containers
- [Before You Start Programming](before-programming.md): which layer the environment belongs to
