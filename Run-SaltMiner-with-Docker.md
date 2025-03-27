Now login to the Azure Container Registry using the contents of the acr-pwd.txt file or the second syntax shown below. Note that you can either issue this command in the same directory as the acr-pwd.txt file or fully qualify the path to the file. One could also create a text file on the server and add the contents of acr-pwd.txt to the new file. All depends on preference and accessibility. It's obvious that neither of these methods is optimal and these authentication methods are temporary.

`sudo docker login -u registrar --password-stdin registry2.saltminer.io < cr-pwd.txt`

Optionally pull the images before before invoking Compose. If you don't do it here the Compose file will take care of it for you. This command must be issued in the same directory as the docker-compose.yml file.

`sudo docker compose pull`

Start the containers by issuing the following command from the directory that contains the docker-compose.yml file.

`sudo docker compose up -d`

You can stop the containers by executing this command from the directory that contains the docker-compose.yml file.

`sudo docker compose down`

# Monitoring Containers

Check on SaltMiner status at least two different ways:

`sudo docker ps`

`sudo docker stats or sudo docker stats --no-stream`

Logs can be viewed in at least two different ways.

`sudo docker-compose logs [add optional container name here]`

`sudo docker logs [container name]`

Upgrades
Newer images can be pulled using sudo docker compose pull or its analog on your distribution of choice. This needs testing before it can be considered a safe upgrade path.