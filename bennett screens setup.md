# Bennett DCR configuration in Visorium

## Introduction

The Bennett DCRs communicate with a third-party system that is capable of uploading media content and retrieving the associated telemetry. This communication is carried out through an MQTT broker and a Controlling System.

The Controlling System (Visorium), the MQTT Broker (Mosquitto), and all display screens must reside on the same network, or at least be able to communicate with each other through appropriate routing rules.

The server or the Virtual MAchine that runs the MQTT Broker (Mosquitto) needs to have the port 1884 open to receive connection from de DCRs

The diagram below illustrates the components that make up the solution and how they interact with one another.


<img src="https://github.com/sebarenzi/visorium/blob/main/images/bennet_components-diagram.png" alt="Description" width="50%" />