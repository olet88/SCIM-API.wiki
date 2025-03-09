Provisioning users work the same way regardless of the approach you use. Provisioning is one-way; IE that you can only provision from Entra ID to your app, not the other way around.

To get started, navigate to Entra ID and create a new **enterprise app** as shown in the menu below:

![image](https://github.com/user-attachments/assets/9204f8f9-45dc-468a-94b6-c55f1c239f28)

## Adding users and groups

In this example, I simply named the app "scimTest". Under **Manage** in the side menu, select **Provisioning**. Now enter your tenant URL. This has to be suffixed by "Scim/V2". If your app uses proper authentication (as it should in production!) you also enter the secret token here. This will be included in the header for all requests. You can test the connection after inputing these variables, after which you can save. An example URL if you use NGrok to test locally, is https://4e43-2a55-799-487-7600-1d15-58nr-7392-28a0.ngrok-free.app/scim/v2.

Navigate back to **Overview**, and start provisioning. Provisioning will happen in 40 minute cycles; this is because of a technical limitation in Entra ID. If you haven't already added users and groups, click "Users and groups" in the side menu. Groups and users will be added with a **POST** verb, while group members are always added later with a **PATCH** verb.

You can also click **Provision on demand** in the side menu and provision users and groups at your own chosen time. Group members must be provisioned the normal way.

## Deleting users and groups

By default, Entra ID will hard delete groups with a **DELETE** verb if you remove groups from the app. With users, it will simply mark them as not active with a **PATCH** verb instead. This API will account for that.

## SCIM provisioning is one-way

User provisioning from Entra ID is one-way; Entra ID cannot directly handle users being added back with a **POST** request without GraphAPI.