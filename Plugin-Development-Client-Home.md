##Client Plugin Development
TrakHound Client uses plugins to display device data as well as perform other tasks. Pre-installed plugins include Dashboard, Table Manager, and Status Data.

Dependencies:
- TH_Configuration
- TH_Global
- TH_Plugins

Client plugins MUST inherit the TH_Plugins.IClientPlugin interface and MUST contain all of the interface's members.

The IClientPlugin interface is below:

```c#
/// <summary>
/// This is the interface for writing Plugins for TrakHound-Client. 
/// All Plugins MUST contain the following properties and methods.
/// </summary>
[InheritedExport(typeof(IClientPlugin))]
public interface IClientPlugin : IPage
{

	/// <summary>
	/// Sets the Title of the Plugin
	/// (ex. TH_Dashboard's Title = "Dashboard")
	/// </summary>
	string Title { get; }

	/// <summary>
	/// Used to describe the functions of the Plugin
	/// </summary>
	string Description { get; }

	/// <summary>
	/// Image associated with the Plugin
	/// </summary>
	ImageSource Image { get; }

	/// <summary>
	/// Author's name
	/// </summary>
	string Author { get; }

	/// <summary>
	/// Any other text associated with the author
	/// (ex. copyright statement)
	/// </summary>
	string AuthorText { get; }

	/// <summary>
	/// Image associated with the author
	/// </summary>
	ImageSource AuthorImage { get; }

	/// <summary>
	/// Name of the software license for the plugin
	/// (ex. GPLv3)
	/// </summary>
	string LicenseName { get; }

	/// <summary>
	/// Actual text of the software license for the plugin
	/// </summary>
	string LicenseText { get; }




	/// <summary>
	/// Url pointing to the 'appinfo' file to use for Automatic Updates (if applicable)
	/// </summary>
	string UpdateFileURL { get; }




	/// <summary>
	/// Used to set the default parent plugin's name 
	/// (ex. if plugin is desiged for Dashboard, DefaultParent should = "Dashboard")
	/// </summary>
	string DefaultParent { get; }

	/// <summary>
	/// Used to set the default parent plugin's category
	/// (ex. if plugin is designed for Dashboard's Pages category, DefaultParentCategory should = "Pages")
	/// </summary>
	string DefaultParentCategory { get; }

	/// <summary>
	/// Used to turn on/off ability for the plugin to accept "child" plugins
	/// </summary>
	bool AcceptsPlugins { get; }

	/// <summary>
	/// Used to force the plugin to open up when intially loaded/enabled
	/// </summary>
	bool OpenOnStartUp { get; }

	/// <summary>
	/// Used to toggle whether to show in App Launcher menu
	/// </summary>
	bool ShowInAppMenu { get; }

	/// <summary>
	/// Contains the Subcategories for this plugin's "child" plugins
	/// (ex. Dashboard has "Pages" as a subcategory)
	/// </summary>
	List<PluginConfigurationCategory> SubCategories { get; set; }

	/// <summary>
	/// Contains the Plugin's "child" plugins
	/// </summary>
	List<IClientPlugin> Plugins { get; set; }



	/// <summary>
	/// Used to initialize the Plugin after the other properties have been set
	/// (ex. called after Devices has been set)
	/// </summary>
	void Initialize();

	/// <summary>
	/// Called when the plugin is shown
	/// </summary>
	void Opened();

	/// <summary>
	/// Called when the plugin is going to be shown. Return false to cancel
	/// </summary>
	/// <returns></returns>
	bool Opening();

	/// <summary>
	/// Called when the plugin is closed
	/// </summary>
	void Closed();

	/// <summary>
	/// Called when the plugin is going to be closed. Return false to cancel
	/// </summary>
	/// <returns></returns>
	bool Closing();


	/// <summary>
	/// Get Data from another plugin
	/// </summary>
	/// <param name="data"></param>
	void GetSentData(EventData data);

	/// <summary>
	/// Send data to other plugins
	/// </summary>
	event SendData_Handler SendData;

	/// <summary>
	/// List of Device_Client objects
	/// </summary>
	ObservableCollection<Configuration> Devices { get; set; }

	/// <summary>
	/// Sets the OptionsPage object to be displayed in the Clients Options menu as a seperate page
	/// (use if Plugin has parameters or options for how it operates or looks)
	/// </summary>
	IPage Options { get; set; }

}   
```

A Client Plugin Template is below:

```c#
/// <summary>
/// Template for a TrakHound Client Plugin using the TH_Plugins_Cient.IClientPlugin interface
/// </summary>
public class Template : IClientPlugin
{

	#region "Descriptive"

	/// <summary>
	/// Plugin Title
	/// </summary>
	public string Title { get { return "Plugin Title"; } }

	/// <summary>
	/// Short Description of the Plugin
	/// </summary>
	public string Description { get { return "Plugin Description"; } }

	/// <summary>
	/// Icon image used for identification
	/// </summary>
	public ImageSource Image { get { return null; } }

	/// <summary>
	/// Name of the Plugin's author
	/// </summary>
	public string Author { get { return null; } }

	/// <summary>
	/// Any additional author information (ex. Copyright Statement)
	/// </summary>
	public string AuthorText { get { return null; } }

	/// <summary>
	/// Icon image associated with the author (ex. Company Logo)
	/// </summary>
	public ImageSource AuthorImage { get { return null; } }

	/// <summary>
	/// Name of the Software License used for the Plugin
	/// </summary>
	public string LicenseName { get { return null; } }

	/// <summary>
	/// Full text of the software license used for the Plugin
	/// </summary>
	public string LicenseText { get { return null; } }

	#endregion

	#region "Plugin Properties/Options"

	/// <summary>
	/// Name of the "preferred" plugin that this plugin is supposed to be a child too (ex. Dashboard)
	/// </summary>
	public string DefaultParent { get { return null; } }

	/// <summary>
	/// Name of the Category inside the parent plugin (ex. Pages)
	/// </summary>
	public string DefaultParentCategory { get { return null; } }

	/// <summary>
	/// Used to turn on/off whether or not this plugin accepts child plugins
	/// </summary>
	public bool AcceptsPlugins { get { return true; } }

	/// <summary>
	/// Used to determine whether this plugin's page is created immediately upon being enabled
	/// </summary>
	public bool OpenOnStartUp { get { return true; } }

	/// <summary>
	/// Used to determine whether to show this plugin in the App Menu
	/// Otherwise this plugin may be launched using a different event (ex. When a device is selected)
	/// </summary>
	public bool ShowInAppMenu { get { return true; } }

	/// <summary>
	/// List of SubCategories for this plugin to use for child plugins (ex. Pages for Dashboard)
	/// </summary>
	public List<PluginConfigurationCategory> SubCategories { get; set; }

	/// <summary>
	/// List of child plugins
	/// </summary>
	public List<IClientPlugin> Plugins { get; set; }

	/// <summary>
	/// List of Configuration objects for each Device
	/// </summary>
	public ObservableCollection<Configuration> Devices { get; set; }

	/// <summary>
	/// IPage object for any options associated with this plugin
	/// </summary>
	public TH_Global.IPage Options { get; set; }

	#endregion

	/// <summary>
	/// Specify the JSON file with the update information for this plugin
	/// </summary>
	public string UpdateFileURL { get { return null; } }

	#region "Methods"

	/// <summary>
	/// Method called whenever the plugin is first loaded or enabled
	/// </summary>
	public void Initialize() { Console.WriteLine(Title + " : Initialize()"); }

	/// <summary>
	/// Method called while TrakHound Client is opening
	/// </summary>
	public bool Opening() { Console.WriteLine(Title + " : Opening()"); return true; }

	/// <summary>
	/// Method called while TrakHound Client is opened
	/// </summary>
	public void Opened() { Console.WriteLine(Title + " : Opened()"); }

	/// <summary>
	/// Method called while TrakHound Client is closing
	/// </summary>
	public bool Closing() { Console.WriteLine(Title + " : Closing()"); return true; }

	/// <summary>
	/// Method called while TrakHound Client is closed
	/// </summary>
	public void Closed() { Console.WriteLine(Title + " : Closed()"); }

	#endregion

	#region "Events"

	public void GetSentData(EventData data) { }

	public event SendData_Handler SendData;

	#endregion

}
```
