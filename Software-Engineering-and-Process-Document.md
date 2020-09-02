# Software Engineering and Process Document

Created by [Michael Chang](https://github.com/engichang1467) - mchang0926@gmail.com (main), mca183@sfu.ca (School)

## Table of Contents

- [Architecture](#architecture)
   - [Overview](#overview)
   - [Docker](#docker)
      - [Containers: A VM-Like Clean Running Environment For Course Navigator](#containers-a-vm-like-clean-running-environment-for-course-navigator)
   - [Heroku](#heroku)

## Architecture

### Overview

[[https://github.com/engichang1467/CourseNavigator/blob/master/assets/CourseNavOverview.png|alt=overview]]

The Course Navigator repository is synchronized with the Course Navigator bot associated with the provided bot token. This is done using a cloud platform system known as Heroku. The bot is deployed with a testing token from the repository master branch deployed with a production token.

1. Before deployment, the script needs to go through a unit test by using two frameworks called Mocha and Chai. 

2. Then, we have to automated by putting the bot inside an isolated environment known as a Docker container, which will make sure that the bot can run and test in different operating systems. 

3. Once everything looks good, we can push our program into our GitHub repository, where our Heroku server can automatically connect to it and run the command through Procfile to launch the app.

### Docker

Docker is a computer program that performs operating-system-level virtualization, also known as containerization. Docker runs software packages called containers which are isolated bundles consisting only of a program and its dependencies such as tools, libraries, and configuration files. Containers are much like virtual machines except they are much more lightweight. Containers are created from images that specify the container’s filesystem and program run commands in a Dockerfile.

#### Containers: A VM-Like Clean Running Environment For Course Navigator

Running Course Navigator in a container brings with it several advantages. These advantages eliminate several categories of bugs stemming from poor package management and inconsistent developer environments. It is highly recommended that Course Navigator be run in a Docker container at all times, including during local testing following the procedures as outlined in the appendix.

| Advantages of Running Course Navigator in a Container | Disadvantages of Running Wall-E in a Container |
|---|---|
| <ul><li> Repeatable builds: no matter which computer is building the image, the same image is built.</li><li>Known starting state: the container is always built from the base image, meaning packages are installed from scratch, avoiding versioning issues and package conflicts.</li><li>Isolation: Course Navigator is isolated from the rest of the system as well as from other instances of itself.</li></ul> | <ul><li>Harder to debug outside of an IDE: while IntelliJ IDEA can attach its debugger to programs inside of a running container, it is much harder without an IDE.</li><li>Harder to access program output: output must be accessed using Docker’s log command or by an IDE.</li></ul> |


### Heroku

Heroku is a cloud platform as a service (PaaS) supporting a variety of programming languages (NodeJS in this case). The Heroku network runs the bot in virtual containers known as "Dynos." which execute on a reliable runtime environment. These Dynos can run the code from the repo.

