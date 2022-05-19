![Plugin Configuration Dialog](img/img_plugin_config_dialog.png)

#### _**Image Location**_  
  Enter the desired path for the location of the image that is generated 
by the plugin. The default location is visible to Indigo and the image 
will be available in the control page editor.

#### _**Main Title**_  
The text of the title for the matrix.

#### _**X Label**_  
The label for the x-axis.

#### _**X Label Rotate**_
If desired, the labels on the x-axis can be rotated. Enter the degrees to
rotate the text.

#### _**Y Label**_  
The label for the y-axis.

#### _**Font**_  
The font that will be used for the image.

#### _**Title Font Size**_
The font size used for the image title.

#### _**Label Font Size**_  
The font size used for the image labels.

#### _**Image DPI**_  
The DPI that will be used to generate the image.

#### _**Override Image Size**_  
If desired, you can override the default image size with dimensions of
your choosing.

#### _**Foreground Color**_  
The color of the plot area.

#### _**Background Color**_  
The color of the background area.

#### _**Node Marker**_  
There are several markers to choose from. Select the desired marker from
the dropdown list.

#### _**Node Color**_  
The color to use for the standard node markers in the image.

#### _**Node Border Width**_  
The width of the node border.

#### _**Node Border Color**_  
The color of the node border.

#### _**Show Key**_  
If desired you can show a key (legend) on the image.

#### _**Unused Nodes**_  
If checked, unused nodes will be plotted. In other words, the plugin will
plot node IDs that don't have a corresponding device (this can happen when
devices are deleted from Indigo.)

#### _**Self as Neighbor**_  
If checked, the plugin will plot each device with itself as a neighbor.

#### _**Color**_  
The color to use for "self as neighbor" nodes.

#### _**Battery Devices**_  
If desired, battery devices can be plotted with a different color to 
differentiate them from mains-powered devices.

#### _**Color**_  
The color to use for battery nodes.

#### _**Invalid Neighbors**_  
If desired, devices with invalid neighbors will be highlighted. This can
happen when a device is deleted, but its corresponding ID still appears
in another device's neighbor list.  This can help identify devices that
should be re-synced to remove invalid neighbors.

#### _**Color**_  
The color to use for invalid neighbors.

#### _**Missing Neighbor 1**_  
If desired, devices that do not include node 1 (the controller) as a
neighbor.

#### _**Color**_  
The color to use for devices with no node 1.

#### _**Lost Devices**_  
If desired, you can highlight devices that have not recently communicated
with the server. 

#### _**Color**_  
The color to use for lost devices.

#### _**Days**_  
The number of days to use to designate a device as lost.
