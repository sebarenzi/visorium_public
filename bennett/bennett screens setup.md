# Visorium Edge — Bennett Simply Secure Payment (SSP) configuration guide

## Infrastructure

The Bennett SSPs communicate with a third-party system that is capable of uploading media content and retrieving the associated telemetry. This communication is carried out through an MQTT broker and a Controlling System.

The Controlling System (Visorium), the MQTT Broker (Mosquitto), and all display screens must reside on the same network, or at least be able to communicate with each other through appropriate routing rules.

The server or the Virtual Machine that runs the MQTT Broker (Mosquitto) needs to have the port 1884 open to receive connection from de SSPs and Controlling System.

The server or the Virtual Machine needs access to the internet using HTTPS (port 443) to access the blob files hosted in Azure Blob Storageb

The diagram below illustrates the components that make up the solution and how they interact with one another.

<img src="https://github.com/sebarenzi/visorium/blob/main/images/bennet_components-diagram.png" alt="Components diagram" width="50%" style="display: block; margin: 0 auto;" />

## Portal Configuration

Once the Visorium server for Bennett displays has been configured, the next step is to create the Stores and Devices.

**Stores:**

 Click on the Stores menu option. On the screen that lists the stores, select "+ New Store" and configure your new store. The only required field is the Name.

<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/portal-new-store.png" alt="new store" width="50%" />

**Devices:**

 Click on the Devices menu option. On the screen that lists the devices, select "+ New Device" and configure your new device. It is important to select Bennett DPT as the Type; otherwise, it will not synchronize correctly.

<img src="https://github.com/sebarenzi/visorium_public/blob/main/images/portal-new-device.png" alt="new device" width="50%" />

## Import Data to Visorium Controlling System

The Controlling System running on the customer's infrastructure synchronizes with the cloud through a blob repository. In other words, the Controlling System continuously checks for new files to download and apply locally.

To ensure that the Controlling System receives the complete database of Stores and Devices, follow these steps:

From the **BENNETT REPORTS** menu, select **Store Reports**.
Click **Generate and Upload**.

The Controlling System will detect the new file almost immediately and apply it locally, enabling it to manage the Bennett SSPs on the local network.

## Telemetry Data Collection

Telemetry data (the number of plays for each media asset) is processed locally by the Controlling System. Every two minutes, the data is aggregated and reported to the cloud, where it can be visualized and used for reporting purposes.
