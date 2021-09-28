## Requests

This is an overview of requests to the master node currently available in _develop_ and expected request and response formats. 

| Endpoint / Topic | Request Message Format | Response Message Format | 
| ---------------- | ---------------------- | ----------------------- |
| /services/topic_subscription | ubii.services.request.TopicSubscription | ubii.general.Success | ubii.general.Error
| /services/server_configuration |  No Message  | ubii.servers.Server
| /services/topic_list |  No Message  | ubii.dataStructure.StringList
| /services/service_list |  No Message  | ubii.services.ServiceList
| /services/client/registration | ubii.clients.Client | ubii.clients.Client | ubii.general.Error
| /services/client/deregistration | ubii.clients.Client | ubii.general.Success | ubii.general.Error
| /services/client/get_list |  No Message  | ubii.clients.ClientList | ubii.general.Error
| /services/device/registration | ubii.devices.Device | ubii.devices.Device | ubii.general.Error
| /services/device/deregistration | ubii.devices.Device | ubii.general.Success | ubii.general.Error
| /services/device/get_list |  No Message  | ubii.devices.DeviceList | ubii.general.Error
| /services/processing_module/database/get | ubii.processing.ProcessingModule | ubii.processing.ProcessingModuleList | ubii.general.Error
| /services/processing_module/database/get_list |  No Message  | ubii.processing.ProcessingModuleList | ubii.general.Error
| /services/processing_module/runtime/add | ubii.processing.ProcessingModuleList | ubii.general.Success | ubii.general.Error
| /services/session/database/delete | ubii.sessions.Session | ubii.general.Success | ubii.general.Error
| /services/session/database/get_list |  No Message  | ubii.sessions.SessionList | ubii.general.Error
| /services/session/database/get | ubii.sessions.Session | ubii.sessions.Session | ubii.general.Error
| /services/session/runtime/get_list |  No Message  | ubii.sessions.SessionList | ubii.general.Error
| /services/session/runtime/get | ubii.sessions.Session | ubii.sessions.Session | ubii.general.Error
| /services/session/database/save | ubii.sessions.Session | ubii.sessions.SessionList | ubii.sessions.SessionList | ubii.general.Error
| /services/session/runtime/start | ubii.sessions.Session | ubii.sessions.Session | ubii.general.Error
| /services/session/runtime/stop | ubii.sessions.Session | ubii.general.Success | ubii.general.Error
