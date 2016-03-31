#EventData
Plugins can communicate with each other using the SendData Event and GetSentData Method. Data is sent using an EventData class as an argument which contains the following properties:

```c#
public class EventData
{
	public string Id { get; set; }

	public object Data01 { get; set; }
	public object Data02 { get; set; }
	public object Data03 { get; set; }
	public object Data04 { get; set; }
	public object Data05 { get; set; }
}
```

The Id is used to identify the 'event' such as 'mtconnect_probe' is sent from the TH_MTConnect Server Plugin containing data returned from a Probe request.

The 5 Data objects are used to send the event's data. These are separated into individual objects instead of a List o array in order to simplify reading the data. If more data is needed, one of the data objects can of course be a list or class containing more data. This also allows for a standard way to share data such as Data01 always contains a TH_Configuration.Configuration object and Data02 always contains the data to be sent.

##Creating EventData
An EventData class can be as simple as just an Id which describes a message (ex. 'Devices Loaded') or can be complex with each data object containing custom classes.

###Example 1:
MTConnect Probe Data sent from TH_MTConnect.Plugin.MTConnect.SendProbeData(). 

```c#
 private void SendProbeData(TH_MTConnect.Components.ReturnData returnData, TH_Configuration.Configuration config)
{
	if (returnData != null)
	{
		var data = new EventData();
		data.Id = "MTConnect_Probe";
		data.Data01 = config;
		data.Data02 = returnData;

		if (SendData != null) SendData(data);
	}
}
```

###Example 2:
TrakHound Client sending 'DevicesLoaded' message to plugins.

```c#
// Send message to plugins that Devices have been loaded
var data = new EventData();
data.Id = "DevicesLoaded";
if (SendData != null) SendData(data);
```




