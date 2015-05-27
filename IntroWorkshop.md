# Introduction to Reststop

Presentation

* mvn -U org.kantega.reststop:reststop-maven-plugin:RELEASE:create
* http://localhost:8080/helloworld
* Edit HelloWorldServlet.java
* Reload the page
* Add compile error to HelloWorldServlet
* Reload
* Discovering the structure
  * webapp/pom.xml `<plugins>..</plugins>`
* Create an API plugin: cd plugins; mvn reststop:create-plugin
  * Name: api
  * What did reststop:create-plugin create?
* Define a service interface in the API plugin
* Export a service (service implementor plugin)
  * Plugin `<dependency>` needs to have `<scope>provided</scope>`
* Import a service (service consumer plugin)
* Configure a plugin
* Create a UI plugin
  * Create IndexServlet for serving index.html
  * Add Bootstrap WebJar `<dependency></dependency>`
  * Add custom Javascript in src/main/resources/assets/
  * Add `<script>` and `<style>`tags for Bootstrap and JS 
* Visit http://localhost:8080/dev
  * What features exists?
  * What can this console be used for?

Experiences, summary, discussion.