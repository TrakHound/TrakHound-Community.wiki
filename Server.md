##Server
TrakHound Server is used to collect, process, and store the data from each device. The data collection is built in but the processing of the data is left up to plugins. Server plugins receive the Probe, Current, and Sample data and can also send data between each other. Preinstalled plugins include Instance Table, Generated Data, Shifts, Cycles, and OEE. Data is stored in a database which is also controlled by plugins. Preinstalled is a MySQL database plugin but any other SQL type of database can be developed. Data can also be stored in multiple databases for redundancy or other uses.

The Server is ran as a Windows application and is controlled by a System Tray Icon menu. The menu contains options to Login / Logout, Start / Stop server, open the Device Manager for configuring the server, and a Console. 

<br>

<div align="center">
  <div>
    <img src="http://feenux.com/github/images/server_menu_01.png"/>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
    <img src="http://feenux.com/github/images/server_menu_02.png"/>
  </div>
</div>

<br><br>

Important messages are displayed as Windows Notifications and others are written to the Console and stored in log files.

![TrakHound Server Notification] (http://feenux.com/github/images/server_notification_01.png)

![TrakHound Server Console] (http://feenux.com/github/images/server_console_01.png)