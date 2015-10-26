2.0
* See [Migrating to Reststop 2](Migrating to Reststop 2)

1.13
* Maven plugin: Support reading RPM version and release number from properties when creating an RPM distro
* Maven plugin now has two plugin lists, <plugins> and <basePlugins>. Allows having a common list of plugins in a parent pom.xml
* Support for injection of Collection<T> with all available services of type T
* Support for exporting a Collection<T>

1.12
* Added Maven 3.3.1+ support for maven plugin [#7](../issues/7)
* Added ability to use system properties directly instead of init parameteres for configuration [#11](../issues/11) 
* reststop:create adds an api plugin, which should always be used for abstractions between plugins
* Improved documentation [#9](../issues/9)
* Fixed stacktrace errors not showing on Window/Firefox [#8](../issues/8)
* Fixed issue with missing applicationName init parameter when building zip/rpm package
* Updated Jetty to 9.2.11.v20150529
* Updated Jersey to 2.17

 
1.11
* reststop:create, reststop:create-plugin are functionally improved, and the generated project made more realistic
* Circular plugin dependencies (unresolvable start orders) are now detected and reported
* "/"-redirects for directory assets now works with both file: and jar: URL resources.
* A global configuration file is now required
* Optional annotation processor now enforces som @Config and @Export restrictions compile time
* Various bug fixes to the Webjars plugin