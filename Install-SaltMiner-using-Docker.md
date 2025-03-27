The following steps walk you through downloading and installing SaltMiner.  It is assumed that you are on a Linux system and have Docker installed.  You will also need to be able to run commands with `sudo`.

# Download SaltMiner setup files

From the linux command prompt run the following:

`wget https://raw.githubusercontent.com/saltworks/saltminer-test/refs/heads/main/releases/download/0.0.0/saltminer.zip`

Now unzip the saltminer.zip file using:

`unzip saltminer.zip`

# Editing the .env file

`nano .env` 

Ensure the following settings are correct
> STACK_VERSION= _this should match your elastic version_

> FLEET_SERVER_URL= _this is the Fleet URL you get from Eastic, see the Elastic setup steps for this information_


Note: The Elastic version can be found by clicking this icon in Kibana 
![image](https://github.com/user-attachments/assets/36158860-e9d0-47bf-bec7-5986debd838b)

# Edit the API configuration

`nano config/saltminer-3.0.0/api/appsettings.json`

Ensure the following settings are correct

> KibanaBaseUrl

> ElasticUsername

> ElasticPassword

> ElasticHttpScheme

> ElasticHost _Elastic URL minus the https://_

> ElasticPort _should be 443 for https_

# Edit the UI-API configuration

`nano config/saltminer-3.0.0/ui-api/appsettings.json`

Ensure the following settings are correctly

> KibanaBaseUrl


# Edit the Python configuration
Python AKA SM25

`nano config/saltminer-2.5.0/Elastic.json`

Ensure the following settings are correctly

> "Host": "_your elastic url here_"

> "Username": "elastic"

> "Password": "_your elastic password_"

> "Scheme": "_https typically_"

> "Port": "_443 typically_"

# Edit the nginx configuration

`nano nginx.conf` 

Find the section under `location /`

Change the following two settings:

> set proxy_pass to your Kibana URL;

> set proxy_set_header   Host --your host name here--;

The following shows an example of a working set of settings. 
Please note **$host MUST be replace with your kiban host** or you will get proxy errors.

> proxy_pass         https://dennis-testing.kb.eastus2.azure.elastic-cloud.com;`
>                 
> proxy_set_header   Host dennis-testing.kb.eastus2.azure.elastic-cloud.com;`

# Running paths.sh

Once the values have been set the paths.sh script can be used to create the necessary folders.

The following commands will allow the paths.sh script to run.

`chmod u+x ./paths.sh`

`sudo ./paths.sh`



