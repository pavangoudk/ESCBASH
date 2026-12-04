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

crashes at 3am

Docker alone has no
auto-restart

users see an error page
until someone notices

Container running

Container down

App stays down

A human restarts it by hand

None of these are Docker's fault. Docker's job is to run a container, and it does that job well. These problems are about running *many* containers *reliably* across *many* machines, and keeping them alive even though each one is ephemeral. That is a different job, and it is exactly the job the next lesson introduces.

← Previous
