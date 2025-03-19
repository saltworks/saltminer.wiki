# Context is key
It's important to understand that by default Docker runs as root. This is why the sudo command is used with every Docker command listed below. If you don't see it used then that's a mistake. Docker will allow you to issue some of these commands without sudo but then subsequent commands will almost certainly fail because of lack of root privileges. If $USER is added to the docker group then sudo can me omitted. That being said, don't forget that context is key and DOCKER RUNS AS ROOT.

# Host Preparation
If Docker is not available already on your host then [consult the installation guide](https://docs.docker.com/engine/install/) for your operating system.

# Docker and OS Detection
Once Docker is installed it is advised to confirm Docker is available and it is setup correctly.  Do the following for these confirmations:

Is Docker installed?

``sudo docker -v``

Is Docker Compose installed?

``sudo docker compose version``

Which OS am I using?

``cat /etc/os-release``

