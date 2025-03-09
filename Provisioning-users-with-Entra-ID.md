Provisioning users work the same way regardless of the approach you use. Provisioning is one-way; IE that you can only provision from Entra ID to your app, not the other way around.

To get started, navigate to Entra ID and create a new **enterprise app** as shown in the menu below:

![image](https://github.com/user-attachments/assets/9204f8f9-45dc-468a-94b6-c55f1c239f28)

In this example, I simply named the app "scimTest". Under **Manage** in the side menu, select **Provisioning**. Now enter your tenant URL. This has to be suffixed by "Scim/V2". If your app uses proper authentication (as it should in production!) you also enter the secret token here. This will be included in the header for all requests.

An example URL if you use NGrok to test locally, is https://4e43-2a55-799-487-7600-1d15-58nr-7392-28a0.ngrok-free.app/scim/v2
