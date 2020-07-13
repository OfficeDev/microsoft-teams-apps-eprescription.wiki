 ## Troubleshooting

## General Template Issues

**Generic possible issues**

Below are certain issues that are common to Power Apps app templates:->

**Problems deploying to a tenant**

1. **Cannot find the data source _Data source name._**

    - **Reasons:** This error usually occurs when SharePoint site/list does not exist, or it belongs to a different tenant.
    - **Fix:** Navigate to the Power Apps portal and edit the app. Ensure the SharePoint list you created is added properly, refresh the data connection and Save the file.


2. **Create SharePoint Lists run failed:**

    - **Reason:** If a SharePoint list with same name is already created in the same site.

    - **Fix:** Try entering a new SharePoint site url

3. **You don't have permission to create this row.Server response : Doctors failed : Something went wrong**

    - **Reasons:** This error occurs when SharePoint data sources is of different connection(tenant)

    - **Fix:** In App remove the existing data sources and add the newly created SharePoint lists

**Didn’t find your problem here?**
<p>Please, report the issue <a href="https://github.com/OfficeDev/issues/new">here</a></p>



