# Overview
The toolbar is used to set the context of the page and to access shortcuts.

# Button Description
![Toolbar](images/toolbar.png)

1. Minimize the toolbar
1. Enable/Disable Speedrun on this repository
2. Set the service. Services are populated from your configuration for this page
3. Set the region. Regions are populated from your configuration for this page. Hidden if there are no regions in configuration.
4. Federate into the AWS console. This uses the account and role for the selected region
5. Federate to service into the AWS console. This uses the account and role for the selected region
6. Get CLI credentials. This uses the account and role for the selected region
7. Copy the account for the current service and region to the clipboard
7. Flush credentials.  If Speedrun is out of sync with the credentials for in the AWS console or CLI, this will reset it so it will force refresh of credentials on the next action that requires them.
8. Access the last 5 GitHub issues you viewed
9. Settings
10. Help