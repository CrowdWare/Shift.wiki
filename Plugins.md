From version 1.1.0 on you are able to create and load plugins to SHIFT.

To create a plugin you have to create a new folder under the data directory crowdware/SHIFT/plugins.
In the following case I have created a folder named Diaspora.
Inside of this directory I have created a plugin-description file named *plugin.qml* (this file should exactly be named like this).

```qml
import at.crowdware.backend 1.0

Plugin 
{
    title: "Diaspora"
    source: "file:///users/art/Library/Application%20Support/CrowdWare/SHIFT/plugins/Diaspora/diaspora.qml"
}
```

The plugin itself will also be stored in a QML file. I named it diaspora.qml for this example.
```qml
import QtQuick 2.12
import QtQuick.Layouts 1.12
import QtQuick.Controls 2.12
import QtQuick.Controls.Material 2.12
import at.crowdware.backend 1.0

Page 
{
	id: page
	title: "Diaspora"

	Text 
	{	
		id: caption	
		anchors.top: parent.top
		anchors.left: parent.left
		anchors.right: parent.right
	   	text: "DIASPORA is a sample plugin."
	   	font.pixelSize: page.height / 40
		anchors.topMargin: page.width / 20
		anchors.leftMargin: page.width / 10
		anchors.rightMargin: page.width / 10
		wrapMode: Text.WordWrap
	}
}
```