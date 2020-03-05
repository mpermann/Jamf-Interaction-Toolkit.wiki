# Using UEX to Install Apple Software Updates

## Setting up the Policy

Setting up your UEX Recipe is super simple 
Use the `00-UEX-Jamf-Interaction-no-grep.sh`
Set the following **Parameter Values**:

**Vendor;AppName;Version** = `Apple;Apple Software Updates;1.0`

**Checks** = `suspackage`

**Apps for Quick and Block** =  `MUST BE BLANK`


**InstallDuration - Must be integer** = `5`

**Maximum deferral - Must be integer** = `3`

**Packages separated by semi-colon** = `MUST BE BLANK`

Trigger Names separated by semi-colon** = Must be the same as the custom event name for the parent policy** I use `softwareupdates`

### Software update checking from Self Service

If you want you can also publish a policy in Self Service to trigger the UEX Recipe with the `00-UEX-Install-via-Self-Service` script. Just set **Parameter 4** to the the same as the Parent Policy.

## The Workflow

* Once the policy runs it first does a `softwareupdate -l` and parses that information to determine what the requirements are.
* If no update, it either exits silently or shows a message that no updates are available when run from Self Service.
* If there **ARE** updates available then it parses out the list and runs the logic below to display they right message to the user. 
* If the user run the update check from Self Service then the updates will download before hand. 

## Logic for the Updates 
* If there are Updates containing `Security` in the name then it marks the UEX as **Critical** and **Compliance**
* If there are Updates containing `macOS` or `OS X` in the name then it marks the UEX as **Compliance** and **Power Required** and the `Install Duration=45`
* If there are Updates containing `Firmware` in the name then it marks the UEX as **Critical**, **Compliance** and **Power Required**
* If any of the updates **require a restart** then it adds the UEX check **Critical** and **Compliance**
* If there is an **iTunes**, **Safari** or **Final Cut Pro X**\* update then it will add the `block` Check and add the app name the the `apps for quit or block` variable for you.

\* _Final Cut Support is as of v4.2.2_

## Managed Updates

If you're in an environment that requires you to manage updates you can use something like [Jamf Netsus](https://github.com/jamf/NetSUS) or[reposado](https://github.com/wdas/reposado).

UEX v4.1+ supports setting the server via another policy or will respect the system configured setting by a profile or the system default.

## Profile Based

If you use a single Apple Software Update Server to host your Update Catalog then it's a good idea to manage the server setting with a Configuration Profile. Use the custom settings payload.
#### Custom Settings
**PREFERENCE DOMAIN**: `com.apple.SoftwareUpdate`

`CatalogURL=https://URLTOYOURCATALOG`

In the 'Jamf Interaction Configuration' options you'll want to leave this option false.
`susSetByTrigger=false`

### Side Note on Multiple ASUS URLs

You could also manage this with a config profiles when you have multiple servers but will need to control this with scoping. 

## Network Range Separated ASUS Catalogs saved in Jamf Pro

To run a policy first before checking for and installing updates you need to change the 'Jamf Interaction Configuration' options below.
> susSetByTrigger=true

> susSettingTriggerName="CustomEventNameHere"

If you have multiple SUS Servers and they're organized by network ranges in the Jamf Pro Server then you can use an API tool to set the SUS server every time it checks for software updates. This mirrors the native Policy functionality by check what network range the computer is in and then sets the SUS server setting to the associated one.

The tool is developed by another person on GitHub, [loceee](https://github.com/loceee).

**GitHub Source** [Set Apple Software Update Server by Network Range](https://github.com/patchoo/patchoo/blob/master/extras/asucatalogset.sh)

**Make sure to read all the information at the top of their script.**