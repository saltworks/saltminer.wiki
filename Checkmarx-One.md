# Checkmarx One

Edit the Checkmarx One configuration file:

    sudo nano /etc/saltworks/saltminer/agent/SourceConfigs/CheckmarxOneConfig.json

Ensure the following and edit as needed

* BaseAddress - should be the base address of your Checkmarx One tenant.
* AuthBaseAddress
* TenantName
* ApiKey

In Saltminer, navigate to the Admin screen which can be found on the PenTest section of SaltMiner
* Choose the PenTest Space from the home screen
* Click the PenTest link
* Click Admin in the upper right of the screen
* Choose Service Job Scheduler
* Click Add to add a schedule job

Set the following settings on the Add Schedule Job

* Name: -Give the schedule job any name-

* Description: -Any description can be used-

* Option: `AgenCron`

* Parameters: `sync -c CheckmarxOne`

* Type: `Command`

* Schedule: You can run the job as frequently as needed, generally every 4 hours works well.

<img width="747" alt="image" src="https://github.com/user-attachments/assets/4d646222-516d-459d-9850-0b2ee838daae" />
