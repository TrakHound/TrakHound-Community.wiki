##Client Plugin Development
TrakHound Client uses plugins to display device data as well as perform other tasks. Pre-installed plugins include Dashboard, Table Manager, and Status Data.

Dependencies:
- TH_Configuration
- TH_Global
- TH_Plugins

Client plugins MUST inherit the TH_Plugins.IClientPlugin interface and MUST contain all of the interface's members.
