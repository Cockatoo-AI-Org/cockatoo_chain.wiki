Welcome to the cockatoo_chain wiki!


## GCP Service Account creation for ADS
if you decide to use service account to call the API, you can follow the steps below:
- Go to Google Cloud, login with your account (sign up if you don't have one.)
- Create your first project (e.g., My First Project) <br>
  <img alt="image" src="https://github.com/user-attachments/assets/030cf233-21e0-4025-8682-ddb42bb88b54" />
- Make sure you are in the correct project: you can check where you are by looking at the top left corner (as shown in the previous screenshot).
- Click on the Navication Menu, then choose "APIs & Services" &rarr; Library <br>
  <img width="370" height="66" alt="image" src="https://github.com/user-attachments/assets/31442aaf-9d01-4dc0-8377-ab84249c93d2" /> <br>
  <img height=50% alt="image" src="https://github.com/user-attachments/assets/5298f234-045c-45df-b70c-881d8319dbcc" />
- Then in the search bar, search which API services in the project that you wish to activate, only then theses services can be used inside your project. In our example, we search for "speech", and find the following 4 results. Then if the project is to build a end to end conversation chatbot with user, then we can activate "speech to text" and "text to speech", as shown below.
  <img width="1309" height="717" alt="image" src="https://github.com/user-attachments/assets/a96381cd-f594-4c64-ac25-2fb50192b973" /> <br>
  <img width="662" height="306" alt="image" src="https://github.com/user-attachments/assets/11c97d8d-cd9e-4f52-976f-57f9a366ed5e" /> <br>
  <img width="662" height="306" alt="image" src="https://github.com/user-attachments/assets/09c2532e-b7ba-4841-8b47-db50849bbf2d" />
- Now, we need to create a service account, so go back to navigation bar, and choose "IAM & Admin" &rarr; "Service Account".
  <img width="488" height="924" alt="image" src="https://github.com/user-attachments/assets/01cd205b-116a-493b-a651-3f6339ea40e3" />
- Click "Create Service Account" button shown at the top of the subpage, and then you will be requested to fill in the step 1 information, as shown below. For your reference, we have filled in some info for your to better understand the meaning of each field.
  <img width="745" height="593" alt="image" src="https://github.com/user-attachments/assets/6eac3420-3515-4171-8c39-8be91bff6ce4" />
- Click on "Createe & Continue" to proceed to step 2. In order for the service account to use the enabled APIs inside the project, we need to give a role to it. This is requested as told by the [doc](https://docs.cloud.google.com/docs/authentication/set-up-adc-local-dev-environment#service-account) that "You must have the Service Account Token Creator (roles/iam.serviceAccountTokenCreator) IAM role on the service account you are impersonating." This is what we are going to do: click in the Role field, and in the filter search for "service account token creator", then select the right role.
  <img width="789" height="621" alt="image" src="https://github.com/user-attachments/assets/a862aa0a-86ed-4725-9d31-631fc823ab31" /> 
- We don't need "Principals with access", so we can skip it by directly clicking on "Done".
  <img width="719" height="452" alt="image" src="https://github.com/user-attachments/assets/e4ccb61b-0fe3-49d2-8f86-caf13d472e68" />
- You will see that a new service account has been created, as shown in the screenshot below.
  <img width="1605" height="433" alt="image" src="https://github.com/user-attachments/assets/8149ba57-ef98-4e9e-9501-5729cacaaeca" />



  





