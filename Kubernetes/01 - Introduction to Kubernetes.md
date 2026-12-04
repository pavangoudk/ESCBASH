# The problem with Docker alone

**Containers are ephemeral.** Ephemeral means short-lived. A container is not a permanent thing. It can go down at any moment, for all sorts of reasons: the app inside it hits a bug and crashes, it runs out of memory, the machine it sits on reboots, or someone stops it by mistake. When the container goes down, the application it was running goes down with it.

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


None of these are Docker's fault. Docker's job is to run a container, and it does that job well. These problems are about running *many* containers *reliably* across *many* machines, and keeping them alive even though each one is ephemeral. That is a different job, and it is exactly the job the next  introduces.



# What is Kubernetes

**Kubernetes is software built to solve exactly the container problems you just saw.** Instead of relying on a single machine with a single pair of hands, it pools many machines together into one group called a cluster, and it runs and manages your containers across that cluster for you.

The shift is in how you work. With Docker alone you run each container yourself and babysit it. With Kubernetes you describe what you want - "keep five copies of this app running at all times" - and Kubernetes makes that true and keeps it true, on its own, day and night.

Two of its abilities map straight onto the pains from the last :

- **Auto-healing.** Because containers are ephemeral, they die. Kubernetes watches for that and starts a fresh replacement automatically, so the 3am crash fixes itself with no human awake.
- **Auto-scaling.** When traffic climbs, Kubernetes adds more copies of your app to share the load, and removes them when the rush passes. The "I suddenly need ten copies" scramble becomes the cluster's job.

It also spreads containers across the machines in the cluster so no single server has to hold everything, and it can roll out a new version gradually so updates happen without downtime. The problems that were yours with Docker alone become things the cluster handles.

The name is often shortened to **k8s** - a "k", then eight letters, then "s". You will see "Kubernetes" and "k8s" used to mean the same thing everywhere.

Over the rest of this skill you will run real containers on a real Kubernetes cluster and watch it do this managing for you. This  is the picture in your head; the hands-on starts soon.


# Docker vs Kubernetes

A question almost everyone asks at this point: if I have Kubernetes, do I still need Docker? Is one replacing the other?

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

That "fleet of machines" has two names worth learning now, because they come up constantly.

- A **node** is a single machine Kubernetes can run containers on. It might be a physical server or a virtual machine in the cloud. To Kubernetes, a node is just "a machine with room to run containers."
- A **cluster** is the whole group of nodes working together under Kubernetes, treated as one big pool of computing power. Instead of thinking "server A, server B, server C," you think "my cluster," and Kubernetes places containers onto whichever node has room.

<img width="412" height="340" alt="image" src="https://github.com/user-attachments/assets/040392e2-bb8c-4ac4-b86d-f7b4612de3d0" />


Add a node and the cluster gets bigger. Remove one and Kubernetes shifts its work to the others. This is how a single container's death stops being a crisis: there is a whole cluster ready to keep your app running.

## What Kubernetes gives you that Docker alone cannot

Once Kubernetes is managing your containers, two big abilities come with it, and both directly answer the problems with Docker alone:

- **Auto-healing.** If a container crashes, Kubernetes notices and starts a fresh one automatically. No human has to wake up at 3am. The system repairs itself.
- **Auto-scaling.** Kubernetes can add more copies of your app when traffic rises and remove them when it falls, on its own. The "I suddenly need ten copies" scramble becomes something the cluster handles for you.

Docker gives you the container. Kubernetes keeps a whole fleet of them alive, spread out, and the right size for the moment. That is the split, and it is why teams use both.


# What is orchestration

Kubernetes is often called a "container orchestrator." That word, orchestration, is worth unpacking, because it captures what Kubernetes actually does.

Think of an orchestra. There are dozens of musicians, each able to play their own instrument well. But if they all just played whenever they liked, the result would be noise. The conductor does not play any instrument. The conductor's whole job is coordination: keeping everyone in time, bringing sections in and out, and making dozens of separate players work as one piece of music.

Container orchestration is the same idea, with containers instead of musicians. Each container runs its own small piece of the application. On their own they are just separate processes. Something has to coordinate them: start them in the right place, keep the right number running, connect them so they can talk to each other, and replace any that fail. That coordinating role is orchestration, and Kubernetes is the conductor.

Here is how the pieces line up:

```
  Orchestra                 Kubernetes
  ---------                 ----------
  conductor                 Kubernetes itself
  musicians                 your containers
  "play this piece"         "keep 5 copies of this app running"
  keeping everyone in time  keeping the right containers running everywhere
```

So when you read that Kubernetes "orchestrates" containers, it means Kubernetes is the coordinator that turns a pile of individual containers into one reliable, running system. It handles placement, health, scaling, and networking so you do not have to conduct each container by hand.

# Kubernetes architecture

A Kubernetes cluster has a handful of parts working together. You will not touch most of them by hand, but knowing what each one does makes everything later much easier to follow. This  goes slowly and assumes you have never seen any of these words before.

## First, one new word: pod

Kubernetes does not run your container directly. It wraps it in something called a **pod** and runs the pod. For now, read "pod" as "your container, with a thin Kubernetes wrapper around it." A pod is the smallest thing Kubernetes runs, and it runs on a node (a machine in the cluster). That is all you need for this ; pods get a whole topic of their own later.

## Two kinds of machines

The machines in a cluster do not all play the same role. They split into two groups.

- **Worker nodes** are the machines that actually run your pods. When your app is running somewhere, it is running on a worker node. Think of them as the hands of the cluster: they do the actual work.
- The **control plane** is the brain of the cluster. It does not usually run your app. Its job is to make decisions and keep watch: where should this pod run, are the right number of copies alive, did something die and need replacing. The control plane holds "what you asked for" and constantly works to make the cluster match it.

You talk to the control plane and say what you want. It arranges for the worker nodes to make it real. Each side is made of a few named parts, so let us open them up.

## Inside the control plane

These four parts run on the control plane and, between them, make all the decisions.

- **API server** - the way in. Every request to the cluster goes through it: your commands, and every other part reporting in. If something wants to read or change the cluster, it talks to the API server. Nothing bypasses it.
- **etcd** - the cluster's memory. It is a database that stores the entire state of the cluster: what you asked for, and what currently exists. When you hear "the cluster remembers," this is where it remembers.
- **Scheduler** - the placer. When a new pod needs to run, the scheduler looks at the worker nodes and picks one that has enough room, then assigns the pod there. It decides *where* a pod runs.
- **Controller manager** - the fixer. It watches the cluster and keeps reality matching your wish. You asked for three copies but only two are running? The controller manager notices the gap and gets a third started.

## Inside a worker node

These three parts run on every worker node and, between them, actually run your pods.

- **kubelet** - the node's agent. It takes the pods assigned to its node, makes sure their containers are actually running, and reports their health back to the control plane.
- **container runtime** - the engine that starts and stops containers on the node. It is the same kind of low-level engine Docker uses. The kubelet tells it what to run.
- **kube-proxy** - the node's networking. It sets up the rules that let traffic reach the pods on that node.

<img width="523" height="299" alt="image" src="https://github.com/user-attachments/assets/8b2efb20-b6ab-4889-848b-852804d5d1be" />


You do not need to memorize this yet. Two things are worth holding onto: every request reaches the **API server** first, and the **kubelet** on some worker node is what ends up running your container. The next  walks one pod through all of these parts, step by step, so you can see how they cooperate.


# How a pod gets deployed

You have met the parts of a cluster. Now watch them work together. This is the single most useful thing to understand early: what actually happens, step by step, between you asking for a pod and that pod running. Follow it once slowly and the whole system stops feeling like magic.

Say you ask Kubernetes to run one pod. Here is the journey.

## Step 1: your request reaches the API server

You run a command asking for a pod. It travels to the **API server**, the one door into the cluster. The API server checks the request makes sense (is it valid, are you allowed) and accepts it.

## Step 2: the desired state is saved in etcd

The API server writes your request into **etcd**, the cluster's memory. At this moment your pod "exists" only as a note in etcd that says "this pod should run." Nothing is actually running yet. Kubernetes now knows what you *want*.

## Step 3: the scheduler picks a node

The **scheduler** is always watching the API server for pods that have no node yet. It notices your new pod, looks at the worker nodes, and picks one with enough room. It tells the API server "put this pod on worker node 2," and the API server records that choice in etcd. The pod now has a home, but still nothing is running.

## Step 4: the kubelet on that node notices

Every **kubelet** watches the API server for pods assigned to its own node. The kubelet on worker node 2 sees "a pod has been assigned to me" and takes responsibility for it.

## Step 5: the container is started

The kubelet tells its node's **container runtime** to pull the image and start the container. The container runtime does exactly that. Your app is now actually running. **kube-proxy** on the node sets up the networking so the pod can be reached.

## Step 6: the status flows back

The kubelet reports "this pod is running and healthy" back to the API server, which saves that in etcd. Now when you ask the cluster how your pod is doing, it can answer, because the real state was written back to memory.

<img width="526" height="322" alt="image" src="https://github.com/user-attachments/assets/94370501-01af-4c3b-a474-5c1fd6b27fb3" />


Notice the pattern: nothing talks to anything else directly. The scheduler, the kubelet, and the controllers all work by watching the **API server** and writing back to it, with **etcd** holding the record. Each part does one small job and reacts to what it sees. That loop - compare what you want to what exists, then close the gap - is the heartbeat of Kubernetes, and it is exactly why the system can heal and scale on its own.

One addition for later: when you ask for several copies of an app rather than one bare pod, the **controller manager** is what creates those pod records in the first place, and each one then flows through the same steps above. You will see this in action when you reach Deployments.



# What Kubernetes does for you

Earlier you saw four situations Docker alone cannot handle. Kubernetes handles all four. Here is each pain and the Kubernetes ability that answers it, so you know what you are working toward in this skill.

## Self-healing

The pain: a container crashes at 3am and stays down until a human restarts it.

Kubernetes constantly checks that the containers you asked for are actually running. If one stops, it starts a fresh replacement on its own, no human needed. This is called self-healing, and it is on by default once your app is managed by Kubernetes.

## Scaling

The pain: traffic jumps tenfold and you need ten copies fast, then back to one when it calms down.

With Kubernetes you change a single number, from one copy to ten, and it starts the extra copies for you. It can even watch the load and adjust the number automatically, up during a rush and down afterward.

## Rolling updates

The pain: shipping a new version means a gap where nothing is serving and users see errors.

Kubernetes replaces the old version with the new one gradually, a few pods at a time, keeping the old ones serving until the new ones are ready. Users keep getting responses throughout. And if the new version is broken, you can roll back to the previous one.

## Service discovery

The pain: pods come and go, and their addresses change, so how does one part of your app reliably find another?

Kubernetes gives a group of pods a single stable name and address that does not change even as the pods behind it are replaced. Other parts of your app talk to that steady name instead of chasing individual pods.

```
  pain (Docker alone)           Kubernetes ability
  -------------------           ------------------
  crash stays down          ->  self-healing
  need 10 copies now        ->  scaling
  update causes downtime    ->  rolling updates
  pod addresses keep moving ->  service discovery
```

Every one of these gets its own topic later, with hands-on practice. For now, this is the payoff: the things that were your problem with Docker alone become the cluster's job with Kubernetes.



# Scenario: Docker or Kubernetes

QuestionA team runs one small internal tool as a single container on one server. It has light, steady traffic, and a quick manual restart on the rare crash is perfectly acceptable to them. They ask whether they should move it to Kubernetes. What is the best advice?

For this case, plain Docker is fine; Kubernetes is worth it when you need many copies, many machines, or automatic healing and scaling✓ Best answerThey must move to Kubernetes immediately, because Kubernetes replaces Docker and Docker is outdatedThey should never use Kubernetes for internal tools under any circumstances.

# Scenario: what Kubernetes is not

QuestionA colleague new to the topic says "Once we adopt Kubernetes, we can throw Docker away, and we won't build images anymore because Kubernetes does everything." Which response is most accurate?

Not quite - you still build images and still need a container runtime; Kubernetes orchestrates containers across machines, it doesn't replace image-building or the engine that runs containers


