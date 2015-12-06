# Versioning

web-chess uses some sort of [semantic versioning](http://semever.org). Since it isn't a library however, the focus isn't on backwards compatibility but rather on the amount of time needed to upgrade.

_major.minor.fix_

* major: An upgrade to a new major version might take some time and effort. There are two possible reason for a change of the major version number:
  * Big changes for the user, e.g. a completely new interface or many important new features
  * Big internal changes, usually requiring a little bit of work to make the upgrade work. For example using a new framework would be a new major version.
* minor: New minor versions usually add one or more small to medium new features and include some bug fixes as well. Updating to a new minor version shouldn't be too much work.
* fix: No new features, only critical bug fixes. Updating should be really easy.

## Version 0.\*.\*

For these version the above is only partially valid. For example minor version might need a lot of work for an upgrade and can introduce big new features or structural changes. Basically the minor version takes the role of the major version here.