The software architecture follows the principles declared by the [[API-Led connectivity|https://blogs.mulesoft.com/dev/api-dev/what-is-api-led-connectivity/]] methodology to develop its backbone and realize the desired integration strategy. API-led connectivity is a methodical way to connect data to applications through reusable and purposeful APIs. These APIs are developed to play a specific role – unlocking data from systems, composing data into processes, or delivering an experience[¹].

The API-led approach usually divides the APIs into three main categories:

1. **System APIs** – these usually access the core systems of record and provide a means of insulating the user from the complexity or any changes to the underlying systems. Once built other APIs can access data without any need to learn the underlying systems and can reuse these APIs in multiple projects. They change rarely and can only interact with their own underlying system and with the Experience APIs.
2. **Process APIs** – APIs that interact with the other two layers and act as an orchestrator. The business logic must be developed only in the Process APIs; the other two layers shall not implement business logic.
3. **Experience APIs** – Purpose-built, are the means by which data can be reconfigured and tailored to the needs of the specific customer. These APIs can change quite often. Interact only with the Process APIs.

To compare the API-Led connectivity to the typical SOA Architecture, we can say that the User Interface can be mapped to the Experience APIs plus the external client application/system, whereas both Process-Centric Services and Business Logic Services are merged into the Process APIs. The System APIs take care of the Data Sources part, acting either as Adapting Services and as Local Database Services.

The picture below shows how the different components of this project fall under the aforementioned categories. As can be seen, the System APIs act as an abstraction layer between the orchestrator and the other systems depicted under their layer. On the other hand, external applications or systems that want to consume services exposed by our components have to interact with their own specific Experience API.

The sketched elements reported in the image have not been developed for the purpose of this project. To simulate the interactions between the upper layers and the Process API - which in turn interacts with System APIs and as a consequence with external services - I have prepared mocked requests using the Postman tool.

![API-led connectivity](https://github.com/introsdeProject194513/Documentation/blob/master/img/IntroSDE_project.png)

[¹] https://blogs.mulesoft.com/dev/api-dev/what-is-api-led-connectivity/