If no versions are specified for your package, Delphinus will simply install the HEAD-Reference of your Default-Branch (Which is usually MASTER). To add versions, simply add a release for your repository on GitHub, everytime you want to release a new version. This limits Delphinus to install only the most recent version (instead of HEAD) and marks a package for update(if it's installed) when a new version is released.

**Important:** if your package does not have any version, it is not possible to reference it in another package as dependency. It is highly advised to add versions to your package. Another advantage is, that a user is notified that an update is available when you release new versions.

