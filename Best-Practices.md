## Best Practices
## Managing user expectations:
1.	Power Platform has been used to build the E-Prescriptions App; Power Automate is used for application workflow and SharePoint is used to store data in List.
    Office 365 User connectors, Office365Outlook connectors, Bookings App, Azure AD Connector
2.	Item level permissions is handled by SharePoint security and ownership and read permission. 
3.	App functions well on Desktops, Tablets, IPads; and on cell phones (iOS and Androids) using "Power Apps" app
4.	Patient records are archived nightly or on an schedule configured by the admin of E-Prescription App. The data is transferred to a Archive SharePoint location. Patient record for the day is transferred to that location such that patient record area is reset to a blank slate every day. 
Archival Instructions
    - Archival flow is to save the data in another list to prevent data loss, where the data from the original SharePoint will be saved to another SharePoint site and the original data gets deleted.
    - Before editing the flow, open a new tab, open the Archival SharePoint site. In the left panel, click on Documents, Create a new Folder as Archival Prescriptions
    - Click on the Recurrence, Click on edit, select show advanced option.
    - Based on the requirement you can change the timezone and time for which the data can be shifted.

        ![Archival Data](/Wiki/images/Recurrence.png)

        ![Archival Data](/Wiki/images/ArchivalData.png)

        ![Archival Data](/Wiki/images/ArchivalCreateFile.png)

        ![Archival Data](/Wiki/images/ArchivalDeleteItem.png)

    - Change the destination Site name to Archival Site Url,

    - Select Destination folder to Archival Prescriptions Folder path.

    - The path looks like this Shareddocuments/Archival EPrescriptions

        ![Archival Data](/Wiki/images/ArchivalCopyfile.png)

5.	Extraction of the patient record is available from the archive location to be exported into a csv (comma separated file ) to be imported in other hospital records systems.
    - Go to the sharepoint locatioon where the data has been archived and click on documents and select "Export to excel" to extract the data to excel and save the file in csv format

        ![Data Extract](/Wiki/images/DataExtract.png)

6.	SP lists are used to store data; Patients List, Doctors List, Hospital List.
Archival Site (with a mirror of patients list that also stores the prescriptions)
7.	Word Template is used for e-prescription generation that is configured by the admin with hospital specific information and during the prescription generation is converted to PDF format 
8.	Age and Gender field can be enabled or hidden for E-Prescription app following the steps in the deployment guide.
