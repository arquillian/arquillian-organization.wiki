Prototyping has been started with JSTestDriver integration with QUnit:
https://github.com/lfryc/jsTestDriver-qunit-tests

It currently allows to run QUnit tests from JSTD command line,
focuses on rapid development.

Possible integration to IDE:

* JSTD deamon needs to be started
* browser is connected to JSTD daemon
* IDE instructs JSTD to load given suite using JSTD descriptor (YAML-based)
* JSTD pushes instructions to browser
* IDE integration ready:
 * IntelliJ IDEA
 * Eclipse

Debugging from IDE is not possible right now.

Integration with Arquillian:

* using Drone starting the browser
* new extension for wrapping JSTD

***
Initial concept discussion: https://community.jboss.org/message/645493#645493

***

# Unsorted thoughts

## Testing JS from Selenium

Aslak commented that it would be good to run JS tests in middle of the Selenium test session.
From this point of view, JSTD integration is not the way.