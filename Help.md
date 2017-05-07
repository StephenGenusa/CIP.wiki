How to use CIP with your project:

### GuiDesigner:
1. Add CIP.js to your script manager
2. Add a System to System Manager, configure it for TCP, port 41794, the IP address of your Control Processor, with Constant Connection enabled.
3. Add a Feedback item to your System.  Set the Regex field to "." (a single period, no quotes).
4. Add/adjust the following Global Tokens to your project (Name, Value) with "Persist?" unchecked for each.  Note: (SystemName) must be replaced with the actual name of the System you use.
<table border="2">
<thead>
<td>Global Token</td><td>Value</td>
</thead>
<tbody>
<tr><td>CIP_System_Names</td><td>(the name you used for your iViewer System)</td></tr>
<tr><td>(SystemName):Feedback_Name</td><td>(The name you use for your iViewer Feedback item)</td></tr>
<tr><td>(SystemName):IP_ID</td><td>(2 character IP ID used in Crestron program)</td></tr>
<tr><td>(SystemName):Online_Digital_Join</td><td>(Digital join number representing connection status)</td></tr>
<tr><td>(SystemName):Digital_Low</td><td>(Join number representing floor of join range)</td></tr>
<tr><td>(SystemName):Digital_High</td><td>(Join number representing ceiling of join range)</td></tr>
<tr><td>(SystemName):Analog_Low</td><td>(Join number representing floor of join range)</td></tr>
<tr><td>(SystemName):Analog_High</td><td>(Join number representing ceiling of join range)</td></tr>
<tr><td>(SystemName):Serial_Low</td><td>(Join number representing floor of join range)</td></tr>
<tr><td>(SystemName):Serial_High</td><td>(Join number representing ceiling of join range)</td></tr>
</tbody>
<tfoot></tfoot>
</table>

### Crestron:
1. Add an XPanel object on the desired IP ID.
2. Configure join signals on the XPanel object as you normally would.

### Advanced use:
You can connect to multiple Control processors with seperate IP ID's and join ranges by adding additional System/Feedback objects, and modifying the Global Tokens appropriately. For example, to have two Systems defined, adjust "CIP_System_Names" to contain the names of all of your Systems, seperated by commas (CIP1,CIP2).  You then must define the additional IP_ID, Online_Digital_Join, and join ranges with the appropriate <SystemName> prefix for your additional systems.  This is has only seen limited testing, use caution.

### FAQ:
1. <BR>Q: <BR>A:
2. <BR>Q: <BR>A: