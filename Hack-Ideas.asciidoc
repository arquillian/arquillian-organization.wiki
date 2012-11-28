This page is a list of hack ideas for Arquillian that might be good candidates to pursue during a hackfest.

* http://arquillian.org/blog/2012/11/05/hack_idea_integrate_thucydides_and_arquillian[Thucydides integration with Arquillian Core and Arquillian Drone]
* Remaining tasks for https://github.com/jmnarloch/arquillian-extension-guice[Arquillian Guice integration]
* GWT testing (https://community.jboss.org/message/757379[prototype / discussion])
* Declarative REST testing (https://github.com/arquillian/arquillian-extension-rest[prototype available])
* https://community.jboss.org/thread/199115[Rule-based test filtering]
* Arquillian Drone + http://fitnesse.org/[FitNesse] (http://iapazmino.me/2012/09/30/the-many-tools-for-testing/[Proposal])
* Arquillian Drone + https://github.com/FluentLenium/FluentLenium[FluentLenium] (https://github.com/papousek/arquillian-extension-fluentlenium[prototype])
* Arquillian Persistence
** Integration with https://github.com/lordofthejars/nosql-unit[NoSQLUnit]
** Data providers inspired by http://testng.org/doc/documentation-main.html#parameters-dataproviders[TestNG mechanism]
** Forge plugin for APE (adding required deps, creating sample test with data set) [or extension to the current one]
** Fluent API for data seeding and matching
* Arquillian Drone + http://code.google.com/p/robotium/[Robotium] (https://community.jboss.org/wiki/GSoC12Ideas#Integrate_Robotium_into_Arquillian_Drone_and_Android_extensions_for_complete_automated_application_testing_on_Android[proposal])
* Arquillian support for http://androidtransfuse.org/[Android Transfuse] (https://community.jboss.org/thread/212268[proposal]) (also see https://github.com/johncarl81/transfuse/blob/master/transfuse/src/test/java/org/androidtransfuse/TransfuseTestInjector.java[TransfuseTestInjector]) 
* Improvements to https://github.com/forge/plugin-arquillian[Arquillian Forge Plugin] and https://github.com/mojavelinux/forge-plugin-arquillian-extensions[Arquillian Extension Forge Plugin]
* Extension that uses project artifact as the deployment (see https://issues.jboss.org/browse/ARQ-74[ARQ-74])
* Multi-vendor container plugin to handle life cycle and deployments based on Arquillian containers (https://community.jboss.org/thread/213638[prototype / discussion])
** in JBoss Forge
** in Gradle (https://github.com/aslakknutsen/arquillian-gradle-plugin[prototype])
* Arquillian mail testing support, perhaps integrating Dumpster
* Arquillian for Eclipse Plugins - is it even useful/possible ?
+
Can Arquillian provide for a nicer/simpler testsetup than maven surefire/PDE test runs do ?
Idea would be to have "normal" junit runs and then via Arquillian setup and deploy the necessary bundles into an Eclipse instance automatically and optimally in a way that don't require a restart of the eclipse workbench (not sure osgi/eclipse have enough isolation for this to work)   
Deployments should be able to declare eclipse target platforms and p2 installable units (IU) similar to what http://eclipse.org/tycho/[Eclipse Tycho] does.

* IDE Share TestCase
+
General idea would be to have a button from IDE where you can share a specific TestCase with some remote 'service'. Possible services could be; Arquillian Issues Tracker, QE Department, Arquillian TestCase Showoff. The plugin should be able to replicate the single TestCase setup as is on the client by reading the Deployment definition + configuration / pom data. The collected data should be packaged up and sent to the 'Service'. The ultimate point would be for someone to be able to fetch a package from the 'service' to explore and run the TestCase locally.
+
Eclipse Mylyn provide a Arc for interacting and connecting to services and could be reused for the custom service communication and jira/bugzilla. Mylyn base is included in Eclipse EE download.

You can also browse the list of https://issues.jboss.org/secure/IssueNavigator.jspa?mode=hide&requestId=12317117[Arquillian starter issues] in the issue tracker or the list of https://community.jboss.org/wiki/GSoC12Ideas#Category_Testing[Arquillian GSoC proposals].

link:Arquillian-Hackerspace[< Return to Arquillian Hackerspace]