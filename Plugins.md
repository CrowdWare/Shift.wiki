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