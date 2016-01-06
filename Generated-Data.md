The Generated Data server plugin is used to both create **Snapshot** data and **Generated Events**. 

#Snapshot Data

Snapshot data is data that represents the current status of the device. This is acts as an extension to the MTConnect Current request in that it can contain MTConnect data items, Generated Events, and values from the generic variable table. This provides a quick easy table to read the current status of any these variables.

#Generated Events

Generated Events are events that are triggered by one or more MTConnect data item. Each event contains a configurable number of possible values and a default value. Each value contains triggers that are the conditions to make the value true. An example of a Generated Event is Production Status which would represent the general status of a device in terms of whether it is in an alert, idle, or full production state. 

<img height="120" src="http://www.feenux.com/github/images/wiki/server/generateddata/server_generateddata_01.png"/>
<br>
<img height="120" src="http://www.feenux.com/github/images/wiki/server/generateddata/server_generateddata_02.png"/>
<br>
<img height="80" src="http://www.feenux.com/github/images/wiki/server/generateddata/server_generateddata_03.png"/>