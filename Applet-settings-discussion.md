* Plans to use JSON files for defining and storing settings


- Setting dialogs (GTK) will be created on-the-fly based on contents of the json file.

_How to access this dialog?  Context menu option for applet?  Via cinnamon-settings?  Maybe as part of the applet install manager?  or as panels (maybe an "Applet" category in the new cinnamon-settings layout, which gets auto-populated based on installed applets that have supplied json files?_

_Also, applet will provide an initial json file.  I guess we copy it to .config/... and maintain an 'active' version (part of the helper object will do this automatically, and 'upgrade' the working file when the seed file changes?_


* API for gjs to include reading of settings, monitoring of changes.  helper will monitor the json file, and will filter that to notify on individual key changes.

* API for python to include reading and writing, as well as auto-dialog builder (and whatever that entails)

Please add to, comment, etc.. so we can crystalize just what we want.

-mtwebster

__Questions__
* Lusito: We support multiple instances of the same applet. What if an applet needs a config "schema" for each instance ?
    `I'm thinking in whatever directory structure we store our 'active' configurations`
    `(in ~/.cinnamon/appletconfig/applet@mtwebster.org for instance) we can suffix the`
    `file with the instance ID, or place it in a subdir of that directory with the subdir named for the instance ID.`