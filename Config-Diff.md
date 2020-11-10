Config Diff (configuration differences) is available for devices. The quokka implementation is pretty simplistic (remember it is a teaching tool), and as such it does not have bells and whistles, such as allowing the user to compare any arbitrary version.

Instead, the way it works is thus: Quokka periodically (e.g. every hour or every day) reads the configuration from each device, and stores these versions in the DB.

> _Note to self: I should check the configuration when I read it, against the previous, and if it is the same, remove the previous, as it is unnecessary. This way I can keep way more versions, and greatly reduce storage requirements on the DB._

***

[[images/config-diff.png]]