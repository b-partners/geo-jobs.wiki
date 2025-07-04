# <center> How to duplicate the geo-jobs env </center>

Main repository url: [https://github.com/b-partners/geo-jobs](https://github.com/b-partners/geo-jobs)

**Steps to follow:**

## Rename the project:
For example, let's rename the project **geo-jobs-1**:
* Modify the app_name:
  * go to the file _[poja.yml](poja.yml)_
  * locate where the app name is defined (under the general section)
  * modify it accordingly
* Update the environment variables keys:
  * go to the file _[poja-custom-java-env-vars.txt](poja-custom-java-env-vars.txt)_
  * modify the SSM Parameter key name if needed
* Update the java client dependency:
  * go to the file _[poja-custom-java-deps.txt](poja-custom-java-deps.txt)_
  * modify the name "geo-jobs" accordingly 
    * ex: from 'app.bpartners:**geo-jobs**-gen:latest' to ''app.bpartners:**geo-jobs-1**-gen:latest'
* Regenerate the poja project using poja-cli

```
python -m poja --poja-conf poja.yml --output-dir=. --github-username=<your-github-username> --github-token=<your-github-token>
```

## Create the needed ssm parameters (Optional)
If the environment variables keys have been updated, you need to update the ssm parameters too.

* Get access to AWS
* Go to SSM Parameter Store
* Click on create new parameter
* Enter the parameter key and its value

## Create and setup new Github repository
Go to the Github organization, create a new repository according to the project, and setup the 
following secrets:
* **AWS_ACCOUNT_ID**
* **DETECTION_API_KEY**
* **DETECTION_API_URL**
* **GEOSERVER_INSTANCE_ID**
* **INSTATUS_500_TMPL_ID**
* **INSTATUS_API_KEY**
* **INSTATUS_GEO_SERVER_TMPL_ID**
* **INSTATUS_PAGE_ID**
* **INSTATUS_RESOLVE_500_TMPL_ID**
* **INSTATUS_RESOLVE_GEO_SERVER_TMPL_ID**
* **POJA_AWS_ACCESS_KEY_ID**
* **POJA_AWS_SECRET_ACCESS_KEY**
* **POJA_GH_TOKEN**
* **POJA_GH_TOKEN_FOR_CONVENTIONAL_CHANGELOG**
* **POJA_GH_USERNAME**
* **PREPROD_AWS_ACCESS_KEY_ID**
* **PREPROD_AWS_SECRET_ACCESS_KEY**
* **PROD_AWS_ACCESS_KEY_ID**
* **PROD_AWS_SECRET_ACCESS_KEY**
* **SONAR_PJ_NAME**
* **SONAR_TOKEN**

## Deploy
To deploy, push the code to the remote repository, in preprod or prod branch, wait for the 
deployment actions to finish and that's it 