Some ideas:

* Deployment of BPEL processes to be performed by Arquillian.
* Deployment of self-contained BPEL processes that mock web-service invocations to external services. Partnerlinks may be decoupled from the actual BPEL process, to allow for mock or stubbed versions to be used in a test.
* Given a predefined input request, the BPEL process under test is expected to return a desired response as output. The test runner would execute a suite of such tests where the input requests and output responses would be defined by a process developer.

More to come...