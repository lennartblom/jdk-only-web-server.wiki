Due to the desired strong abstraction change towards the detailed processing of the HTTP standard I have refreshed my knowledge of the processing within the RFC documents (https://tools.ietf.org/html/rfc2616#section-10.2.1) as well as some tutorials.

From an architectural point of view, HTTP communication is just an interface to ensure communication with other hosts / clients. Therefore I have decided that within the business logic and the persistence layer no information about the use of the HTTP interface may occur.

The hexagonal architecture (often used in microservices) is suitable for this requirement. In our case, inbound HTTP calls go through the HTTP adapter into the business logic. The data generated or to be retrieved then flows to an external adapter. This architecture allows me a clean separation and above all an elegant reusability of the respective business logic. 

After the training in the Java low-level implementation and conception phase was completed, I roughly prepared the respective process steps for the HTTP processing and the following business logic within a BPMN diagram ([Camunda Modeler](https://camunda.com/bpmn/tool/)). 

This was followed by the implementation of a suitable HttpRequest class, which was to coordinate the necessary information for controlling the software components. Especially within the HttpRequest class it was advantageous to implement the programming routines using TDD. 

Afterwards, it was possible to concentrate on the implementation of the respective services. By means of adapter-independent input parameters (basic data / DTOs), development is completely independent of HTTP handling for the beginning and can be created autonomously.

As soon as the corresponding elements for the base HTTP server [feature #6](https://github.com/lennartblom/jdk-only-http-server/issues/6) were completed, I decided to implement [feature #3](https://github.com/lennartblom/jdk-only-http-server/issues/3), [feature #2](https://github.com/lennartblom/jdk-only-http-server/issues/2) and [feature #12](https://github.com/lennartblom/jdk-only-http-server/issues/12). So I could check directly if the chosen architecture approach pays off. Thus [feature #5](https://github.com/lennartblom/jdk-only-http-server/issues/5) could be realised afterwards with only a few adjustments to the evaluated DTOs and [feature #4](https://github.com/lennartblom/jdk-only-http-server/issues/4) without respective adjustments of the business logic.


In the context of a SCRUM retrospective I give the following personal summary after successful completion of the task:
(Oriented by  [Atlassian's template](https://confluence.atlassian.com/doc/blog/2015/08/create-sprint-retrospective-and-demo-pages-like-a-boss) Confluence)

**What did I do well?**

1. Architecture and Separation of Adapter/Business Logic
2. abstraction of the HttpRequest class
3. Data validation for [feature #3](https://github.com/lennartblom/jdk-only-http-server/issues/3)

**What should I have done better?**

1. HttpResponse return not abstracted
2. Tests for the whole process (were only sporadically approached by me via [Postman](https://github.com/postmanlabs) / Browser)


The resulting todos would then be: to put energy into the http response abstraction. This will surely result in the solution and improvement of the testability of the whole process.


All in all an exciting task, which once again brought back my forgotten respect for all the frameworks out there. With Springboot and the related transfer of the abstraction level, you can then concentrate on what you can call "business logic". Whereby one realises again with such tasks, where one could certainly turn some screws "performance-wise"!
