# ELK Stack Configuration via Azure

## Configuring Elastic and Kibana instances

Add a [Elastic Cloud (Elasticsearch) – An Azure Native ISV Service](https://www.elastic.co/guide/en/cloud/current/ec-azure-marketplace-native.html) resource. The resource is named `sm-elk` in this document.

After deployment is complete, navigate to Elastic Cloud by clicking on 'Manage Changes in Elastic Cloud' in the Azure resource.

![image](https://github.com/user-attachments/assets/56ec8657-19c8-44d4-894d-9cfa58ad9a40)

Select the desired deployment if you have more than one. The deployment landing page has the links to Elastic and Kibana. Record these for use in the SaltMiner configuration files.

The Fleet endpoint is available here as well. Record the Fleet endpoint.

![image](https://github.com/user-attachments/assets/a4ddfd5e-2235-4322-93f7-da9e1f8c2d72)

It's not clear where to acquire the elastic user's password so generate a new one. Click the Security link then the 'Reset password' link. You'll have the opportunity to download the new password in a CSV file. Do this. Note that the downloaded CSV file might have a CRLF pair at end of password. Make sure that you sanitize the password before adding to any configuration files. 

![image](https://github.com/user-attachments/assets/d2b09d74-3e54-4868-92bd-92c92d79a354)

## Fleet Usage

Navigate to the Fleet area of Kibana. Then create a policy named SaltMiner. Don't worry about the details of this policy. We're only creating it so that we can acquire an enrollment token.

![image](https://github.com/user-attachments/assets/25ff762a-e68e-446a-bd57-fd1dcf88baa6)

Next, navigate to Enrollment Tokens and record the value shown here.

![image](https://github.com/user-attachments/assets/f3d1783e-23c8-430a-a2ce-5daae8194b55)