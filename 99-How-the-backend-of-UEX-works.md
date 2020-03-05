## PleaseWaitUpdater
* Starts the progress bar indicator for long installs and displays the requirements of the UEX Policy.

## UEXDeferralservice
* This checks the system for existing UEX policies that have been deferred by the user and runs them when enough time has passed.

## UEXblockAgent
* This agent scans the list of applictions from the UEX recipe and if the app is opened it quits it immediatly. 

## UEXlogoutAgent
* This agent prompts and then logs the user out of their account after all policies have completed.

## UEXrestartAgent
* This agent prompts then restarts the computer after all policies have completed.

## uex_inventory_update_agent
* Used to update the inventory when the deferral status changes or when the install has ben run.
