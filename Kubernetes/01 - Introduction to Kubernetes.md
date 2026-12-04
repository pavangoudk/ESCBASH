# The problem with Docker alone

Lesson**Containers are ephemeral.** Ephemeral means short-lived. A container is not a permanent thing. It can go down at any moment, for all sorts of reasons: the app inside it hits a bug and crashes, it runs out of memory, the machine it sits on reboots, or someone stops it by mistake. When the container goes down, the application it was running goes down with it.

On your own laptop, with Docker, that is manageable. You notice, you run the container again, life goes on. The trouble is that real systems are not one container on a laptop with you watching. They are many containers that must stay up around the clock, and "just run it again by hand" stops working. Here are four everyday situations where Docker on its own has no answer.

## The container crashes at 3am

Your app container hits a bug and stops at three in the morning. With plain Docker, it stays stopped until a human notices and runs it again. Your users stare at an error page the whole time, and nobody is awake to fix it.

## You suddenly need ten copies

A sale goes live and traffic jumps tenfold. One container cannot keep up. You want ten copies running to share the load, and you want them gone again when the rush passes. Starting and stopping all of those by hand, at the right moment, is a scramble.

## One server runs out of room

Containers use memory and CPU. Pile enough onto a single server and it fills up, with no space for the next one. Now you need a second server, and a third. Someone has to decide which container goes where, and keep track as things change.

## You need to update without downtime

A new version of your app is ready. If you stop the old container and then start the new one, there is a gap where nothing is serving and users see errors. You want the new version rolled out gradually, with the old one still handling requests until the new one is ready.

<img width="373" height="322" alt="image" src="https://github.com/user-attachments/assets/03c835f1-819d-454e-90cf-f729bef869d6" />


None of these are Docker's fault. Docker's job is to run a container, and it does that job well. These problems are about running *many* containers *reliably* across *many* machines, and keeping them alive even though each one is ephemeral. That is a different job, and it is exactly the job the next lesson introduces.

← Previous



# What is Kubernetes

Lesson**Kubernetes is software built to solve exactly the container problems you just saw.** Instead of relying on a single machine with a single pair of hands, it pools many machines together into one group called a cluster, and it runs and manages your containers across that cluster for you.

The shift is in how you work. With Docker alone you run each container yourself and babysit it. With Kubernetes you describe what you want - "keep five copies of this app running at all times" - and Kubernetes makes that true and keeps it true, on its own, day and night.

Two of its abilities map straight onto the pains from the last lesson:

- **Auto-healing.** Because containers are ephemeral, they die. Kubernetes watches for that and starts a fresh replacement automatically, so the 3am crash fixes itself with no human awake.
- **Auto-scaling.** When traffic climbs, Kubernetes adds more copies of your app to share the load, and removes them when the rush passes. The "I suddenly need ten copies" scramble becomes the cluster's job.

It also spreads containers across the machines in the cluster so no single server has to hold everything, and it can roll out a new version gradually so updates happen without downtime. The problems that were yours with Docker alone become things the cluster handles.

The name is often shortened to **k8s** - a "k", then eight letters, then "s". You will see "Kubernetes" and "k8s" used to mean the same thing everywhere.

Over the rest of this skill you will run real containers on a real Kubernetes cluster and watch it do this managing for you. This lesson is the picture in your head; the hands-on starts soon.


# Docker vs Kubernetes

# LessonA question almost everyone asks at this point: if I have Kubernetes, do I still need Docker? Is one replacing the other?

No. They do different jobs, and they work together.

**Docker builds and runs a single container on a single machine.** You give it an image and it starts a container from that image. That is its job, and Kubernetes does not replace it.

**Kubernetes orchestrates many containers across many machines.** It does not build images and it does not, by itself, run a container on a bare machine. Instead it decides which machine each container should run on, tells that machine to start it, watches it, and replaces it if it fails. To actually start the container on a machine, Kubernetes uses a container runtime - the same kind of low-level engine Docker is built on.

So the relationship is not "one or the other." You build your image with Docker, and Kubernetes runs many copies of that image across a fleet of machines for you.

× Docker- Builds an image
- Runs one container on one machine
- You start and stop it by hand
- No idea about "10 copies"
- No idea about other machines

× Kubernetes- Does not build images
- Runs many containers on many machines
- You declare what you want, it maintains it
- Keeps exactly the number of copies you asked for
- Spreads containers across all machines

## Cluster and nodes

# That "fleet of machines" has two names worth learning now, because they come up constantly.

- A **node** is a single machine Kubernetes can run containers on. It might be a physical server or a virtual machine in the cloud. To Kubernetes, a node is just "a machine with room to run containers."
- A **cluster** is the whole group of nodes working together under Kubernetes, treated as one big pool of computing power. Instead of thinking "server A, server B, server C," you think "my cluster," and Kubernetes places containers onto whichever node has room.

Cluster: all nodes together, as one pool

Node - machine 2

container

Node - machine 1

container

container

Add a node and the cluster gets bigger. Remove one and Kubernetes shifts its work to the others. This is how a single container's death stops being a crisis: there is a whole cluster ready to keep your app running.

## What Kubernetes gives you that Docker alone cannot

# Once Kubernetes is managing your containers, two big abilities come with it, and both directly answer the problems with Docker alone:

- **Auto-healing.** If a container crashes, Kubernetes notices and starts a fresh one automatically. No human has to wake up at 3am. The system repairs itself.
- **Auto-scaling.** Kubernetes can add more copies of your app when traffic rises and remove them when it falls, on its own. The "I suddenly need ten copies" scramble becomes something the cluster handles for you.

Docker gives you the container. Kubernetes keeps a whole fleet of them alive, spread out, and the right size for the moment. That is the split, and it is why teams use both.

← Previous


