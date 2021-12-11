This is an overview of requests to the master node currently available in _develop_ and expected request and response formats. 
You can make requests using the ZMQ-Service or the REST-Server.
When starting the master node, you can see the respective ports

```
ZMQ-Service | ready | ZMQ-REPLY tcp://*:8101
REST-Server | ready | POST service route http://*:8102/services
...

```

When you use the REST Server, append the topic from the table to the url, e.g. `http://127.0.0.1:8102/services/service_list`. When you use ZMQ, publish as subtopics of `services` e.g. `services/service_list`.

| Endpoint / Topic | Request Message Format | Response Message Format | 
| ---------------- | ---------------------- | ----------------------- |
|topic_subscription|ubii.services.request.TopicSubscription|ubii.general.Success,ubii.general.Error|
|server_configuration|NoMessage|ubii.servers.Server|
|topic_list|NoMessage|ubii.dataStructure.StringList|
|service_list|NoMessage|ubii.services.ServiceList|
|client/registration/registration|ubii.clients.Client|ubii.clients.Client,ubii.general.Error|
|client/deregistration/deregistration|ubii.clients.Client|ubii.general.Success,ubii.general.Error|
|client/get_list/get_list|NoMessage|ubii.clients.ClientList,ubii.general.Error|
|device/registration/registration|ubii.devices.Device|ubii.devices.Device,ubii.general.Error|
|device/deregistration/deregistration|ubii.devices.Device|ubii.general.Success,ubii.general.Error|
|device/get_list/get_list|NoMessage|ubii.devices.DeviceList,ubii.general.Error|
|processing_module/database/get/database/get|ubii.processing.ProcessingModule|ubii.processing.ProcessingModuleList,ubii.general.Error|
|processing_module/database/get_list/database/get_list|NoMessage|ubii.processing.ProcessingModuleList,ubii.general.Error|
|processing_module/runtime/add/runtime/add|ubii.processing.ProcessingModuleList|ubii.general.Success,ubii.general.Error|
|processing_module/runtime/remove/runtime/remove|ubii.processing.ProcessingModuleList|ubii.general.Success,ubii.general.Error|
|session/database/delete/database/delete|ubii.sessions.Session|ubii.general.Success,ubii.general.Error|
|session/database/get_list/database/get_list|NoMessage|ubii.sessions.SessionList,ubii.general.Error|
|session/database/get/database/get|ubii.sessions.Session|ubii.sessions.Session,ubii.general.Error|
|session/runtime/get_list/runtime/get_list|NoMessage|ubii.sessions.SessionList,ubii.general.Error|
|session/runtime/get/runtime/get|ubii.sessions.Session|ubii.sessions.Session,ubii.general.Error|
|session/runtime/add/runtime/add|ubii.sessions.Session|ubii.sessions.Session,ubii.general.Error|
|session/database/save/database/save|ubii.sessions.Session,ubii.sessions.SessionList|ubii.sessions.SessionList,ubii.general.Error|
|session/runtime/start/runtime/start|ubii.sessions.Session|ubii.sessions.Session,ubii.general.Error|
|session/runtime/stop/runtime/stop|ubii.sessions.Session|ubii.general.Success,ubii.general.Error|
|latency_clients_list|NoMessage|ubii.clients.ClientList|
