---
layout: default
title: "Docker Volumes + Live website editing"
date: 2026-11-28
---

Your website is up and running and all the ideas you had have come together perfectly. You sleep on it and the next morning you have a great idea to improve on your website. 🤔🤔🤔

*Uuuurg! Rebuild the Docker image afresh?*

Not necessarily. Let's discuss a 'shortcut': **Docker mounts and persistent storage.**

Docker has different ways of mounting storage into containers
* Bind mount; allows us to link directories
* volumes; persistent stores for containers that are created and managed by Docker. 

By default, data inside a container is temporary(writable layer) and docker volumes give us a durable storage so that data is not lost when the container is deleted or stopped.
This feature mimics that of EBS volumes for EC2 instances. 😃😃

A bind mount provides a way to share files or directories between the host and container so that the file can 'persist' within the host even after the container is stopped or removed.

Volumes usually exist outside the image unlike the COPY instruction in a Dockerfile that exists within the image layer and changes require a new image build and container.

I already created index.html and Dockerfile files that were saved in my Day2 directory that is in the host. Removing my containers did not affect these. 

![files](directoryfiles.png)

## Container with a Volume

Let'start an Apache server container in the background called `day3-apache-app`, with host port 8080 and container port 80.

`docker run -d --name day3-apache-app -p 8080:80 -v "$(pwd)":/usr/local/apache2/htdocs httpd:2.4`

* `docker run` creates the new container using the official docker image `httpd:2.4` directly. No local dockerfile is used.

* `-d`(detached mode) prints the ID instead of live logs from the server.

* `-v "$(pwd)":/usr/local/apache2/htdocs` creates a *bind mount* that connects my current directory *Day2* on the host to web root directory(/usr/local/apache2/htdocs) inside the Apache Sever that's in the container.

`"$(pwd)"` tells us where we are(directory) and pastes the full path directly onto the command, where $(pwd) was. *(Command substitution)*

**So why do we have to mount?🤓**

Mounting my folder onto the web root replaces the default folder inside the running container with my local file, index.html since they are linked.

*This is the logic that enables me to make changes that reflect automatically.*

![Container](container.png)

## Let's test our theory!
The website has now been built afresh and due to our mount, everything is still the same as when I built it using my own custom Dockerfile.

Let's make a few changes to my file.

`nano index.html`

The changes reflect automatically😃.

![web1](webpagebefore.png) ![web](webchanges.png)

## Volume verification
A deep dive into the details of our container. 

`docker inspect day3-apache-app`

The output is a comprehensive json format output, that includes the **Mount** section. 
Here, the source is the path to my shared folder 'Day2' and destination shows the folder inside day3-apache-app container that is linked to it.

![mount](mountsection.png)

## Cleanup!
Let's wrap up.🏁

List of volumes;

`sudo docker inspect --format='{{range .Mounts}}{{println .Type .Source .Destination}}{{end}}' day3-apache-app`

Running containers; `sudo docker ps`

Stop running container;`sudo docker stop day3-apache-app`

Remove container;`sudo docker rm day3-apache-app`

Verify successful execution;` sudo docker system prune -a -f`

Verify existence of my local files;`ls -la`

![cleanup](cleanup.png)

## Summary
This was really insightful and helpful to relate the concepts with what I am already familiar with. Using volumes to rebuild is clearly faster and less frustrating.

The most challenging part for me initially was understanding how the commands help me execute the tasks. 
Have I fully figured it out? 🤔 Work in progress!




