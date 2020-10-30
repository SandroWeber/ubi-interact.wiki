## General

Ubi-Interact aims to provide all the utilities you need to develop applications distributed over many devices, systems & processes - bringing all of them together by handling data communication, analyzation and transformation between them.

<img src="https://github.com/SandroWeber/ubi-interact/blob/main/media/images/ubii-overview.jpg" alt="Ubi-Interact Logo" width="800"/>

Communication is handled over topics via a publish/subscribe pattern. A central master node will handle communication between all participating client nodes. Connections can be established using ZeroMQ or web interfaces (RESTful, websockets). Data formats are defined using [Google Protocol Buffers](https://developers.google.com/protocol-buffers/) (protobuf) allowing you to re-use and expand existing data formats.

If you need to do more with your data than simply send & receive and you need to process and transform it in an abstract or device-agnostic fashion, Ubi-Interact also offers possibilities to establish Processing Modules. They allow you to write black-boxes of functionality defined by their input/output formats (again using protobuf) that can also be re-used and re-wired in different contexts/application scenarios.

## Clients, Devices, Components

Client nodes are the individual connection endpoints and can therefore be seen as synonymous with a process running on a physical machine somewhere in the network. They offer all the base functionality for service calls and topic data communication.

Using the client node to publish your device / process data as well as receiving data from other participants, you can introduce some further hierarchical ordering to support inference, discovery & management of data channels. Client nodes can submit device specifications which in turn contain components. 