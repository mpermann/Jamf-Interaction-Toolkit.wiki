# As easy as 123

1. Download the [latest release](https://github.com/green-philodendron/Jamf-Interaction-Toolkit/releases/latest).
1. Edit the **`00-UEX-Jamf-Interaction-no-grep.sh`** script with your desired configuration settings.
1. Replace all the scripts from the `Scripts` folder onto your Jamf Pro Server.

  * In **`Jamf Admin.app`** this is simple as a drag and drop then clicking **`Replace`**
  * From your Jamf Pro Server you'd have to do this with copy and paste
    * __Hoping to develop a new solution once the new Univeral API is done from Jamf__

### Do I need to re-run the API confiruation tool?

Only if major features are announced that you want to leverege new features like the ones below. 

**Be sure to read the release notes as these features will speficy if the API config tool is required to enable**

* [08-Making-UEX-Features-Work-With-Jamf-Check-in](https://github.com/green-philodendron/Jamf-Interaction-Toolkit/wiki/08-Making-UEX-Features-Work-With-Jamf-Check-in) 
* [06-Space-Detection-Notification-Service-Desk-Tickets](https://github.com/green-philodendron/Jamf-Interaction-Toolkit/wiki/06-Space-Detection-Notification-Service-Desk-Tickets)

### Do I need to make a new UEX Resouces PKG?

Only if you want to add new branding or leverege new features like the ones below. 

* [Creating Helpdesk tickets via App Restriction](https://github.com/green-philodendron/Jamf-Interaction-Toolkit/wiki/06-Space-Detection-Notification-Service-Desk-Tickets#creating-helpdesk-tickets-via-app-restriction)