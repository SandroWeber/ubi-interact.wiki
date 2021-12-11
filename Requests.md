This is an overview of requests to the master node currently available in _develop_ and expected request and response formats. 
You can make requests using the ZMQ-Service or the REST-Server.
When starting the master node, you can see the respective ports

```
ZMQ-Service | ready | ZMQ-REPLY tcp://*:8101
REST-Server | ready | POST service route http://*:8102/services
...

```

When you use the REST Server, append the topic from the table to the url, e.g. `http://127.0.0.1:8102/services/service_list`. When you use ZMQ, publish as subtopics of `services` e.g. `services/service_list`.

Requests marked as "Returns Error" can also reply with a `ubii.general.Error` containing additional information.

| Endpoint / Topic | Request Message Format | Response Message Format | Returns Error |
| ---------------- | ---------------------- | ----------------------- | ------------- |
|topic_subscription|ubii.services.request.TopicSubscription|ubii.general.Success|:heavy_check_mark:|
|server_configuration|NoMessage|ubii.servers.Server|:x:|
|topic_list|NoMessage|ubii.dataStructure.StringList|:x:|
|service_list|NoMessage|ubii.services.ServiceList|:x:|
|client/registration/registration|ubii.clients.Client|ubii.clients.Client|:heavy_check_mark:|
|client/deregistration/deregistration|ubii.clients.Client|ubii.general.Success|:heavy_check_mark:|
|client/get_list/get_list|NoMessage|ubii.clients.ClientList|:heavy_check_mark:|
|device/registration/registration|ubii.devices.Device|ubii.devices.Device|:heavy_check_mark:|
|device/deregistration/deregistration|ubii.devices.Device|ubii.general.Success|:heavy_check_mark:|
|device/get_list/get_list|NoMessage|ubii.devices.DeviceList|:heavy_check_mark:|
|processing_module/database/get/database/get|ubii.processing.ProcessingModule|ubii.processing.ProcessingModuleList|:heavy_check_mark:|
|processing_module/database/get_list/database/get_list|NoMessage|ubii.processing.ProcessingModuleList|:heavy_check_mark:|
|processing_module/runtime/add/runtime/add|ubii.processing.ProcessingModuleList|ubii.general.Success|:heavy_check_mark:|
|processing_module/runtime/remove/runtime/remove|ubii.processing.ProcessingModuleList|ubii.general.Success|:heavy_check_mark:|
|session/database/delete/database/delete|ubii.sessions.Session|ubii.general.Success|:heavy_check_mark:|
|session/database/get_list/database/get_list|NoMessage|ubii.sessions.SessionList|:heavy_check_mark:|
|session/database/get/database/get|ubii.sessions.Session|ubii.sessions.Session|:heavy_check_mark:|
|session/runtime/get_list/runtime/get_list|NoMessage|ubii.sessions.SessionList|:heavy_check_mark:|
|session/runtime/get/runtime/get|ubii.sessions.Session|ubii.sessions.Session|:heavy_check_mark:|
|session/runtime/add/runtime/add|ubii.sessions.Session|ubii.sessions.Session|:heavy_check_mark:|
|session/database/save/database/save|ubii.sessions.Session,ubii.sessions.SessionList|ubii.sessions.SessionList|:heavy_check_mark:|
|session/runtime/start/runtime/start|ubii.sessions.Session|ubii.sessions.Session|:heavy_check_mark:|
|session/runtime/stop/runtime/stop|ubii.sessions.Session|ubii.general.Success|:heavy_check_mark:|
|latency_clients_list|NoMessage|ubii.clients.ClientList|:x:|
