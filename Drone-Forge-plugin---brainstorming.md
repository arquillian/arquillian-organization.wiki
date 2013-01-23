## Arquillian plugin

**is already able to:**
* Arquillian testing scaffolding
  * Dependencies: arquillian-bom, arquillian-junit-container
  * Setup container profiles
  * Adding empty arquillian.xml
  * Adding container configuration to arquillian.xml
* Generating test classes
* Exporting deployments

## Drone plugin

**should:**
* Drone testing scaffolding
  * Add Drone dependencies to pom.xml
  * Add browser dependencies to pom.xml
  * Add browser profiles to pom.xml
  * Add hack which solves resource filtering for arquillian.xml (only arquillian.xml a arq.properties)
  * Add webdriver configuration to arquillian.xml
* Graphene support
  * Use of Graphene by default
  * Graphene testing scaffolding
  * Add Graphene dependencies to pom.xml
  * Add Graphene configuration to arquillian.xml
* Generate Hello World test with 
  * @Drone, @ArquillianResource url
  * With use of maven-importer create @Deployment section of the test, feedback required for maven-importer, see whether it is optimized, feature request for caching functionality (need for timestamp). In the end an user just provides e.g. richfaces-showcase.pom.xml and maven-importer will create a .war which will then use for deployment.
  * simple test which will load http://localhost:8080/contextRoot
  * sleep
  * it will showcase the most cool Graphene features (guards, waitings)
  * it should be commented, avoid third party (e.g. traditional Google use case)
  * import static. ….Graphene.*;

## General comments

* go for now with activating profiles from IDE , maven
  * can Forge tell IDE which profile activate, questions for Forge developers
* Selenium server starting - important
  * drone development start
  * switch to remote-reusable profile
  * quite tricky (server can be already running), lot of ways to download and start the server
  * it can use drone selenium server extension
  * or do everything from scratch: download selenium server, start it
  * or develop drone-maven-plugin which will use drone extension to achieve selenium server starting
  * The drone extension needs refactoring: so it will not use Arquillian and I can delegate to this extension
  * the version of selenium-server can be retrieved from CLASS_PATH or from pom.xml
  * setup logging levels
  * starts it
  * **go for now with putting together a guide how to do this, which can be added to docs, then incorporate to plugin**
* exporting of the deployment -  try it, see whether it is doing by maven or shrikwrap API
see whether it can work with arquillian-maven plugin (Davide D‘Alto)

## Future

* identify RichFaces usage
* Generate Page Object and Page Fragments
  * add @FindBy fields (they can be pre populated or populated with user defined values)
  * use of metawidget