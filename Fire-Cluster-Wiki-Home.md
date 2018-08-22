# Welcome
Welcome to the FireCluster wiki
Here I am documenting the design and construction of a small cluster of Friendly ARM NanoPi Fire 3 single board computers (SBCs).
## Why build a cluster of SBCs?
An important question, what do I intend to do with this?
1. Learn how to construct a SBC cluster
2. Learn a little about Linux in general, Cluster computing in particular to experiment with Docker, Kubernetes, etc.
3. Have a platform for emulation of many IoT devices on Modbus, OPC UA, and MQTT (Sparkplug) protocols, including integration of sensors directly to the SBC or indirectly via Arduino, and play with Honeywell Sentience, AWS IoT and Azure IoT technologies.
4. Have a cheap parallel CPU platform for Machine Learning and Data Analytics for some ML projects

## What was the inspiration?
The design and construction borrows heavily from the inspiration at climbers.net, specifically in this case this 96 core cluster based on the same hardware platform:
<https://climbers.net/sbc/nanopi-fire3-arm-supercomputer/>
![Image of climbers.net nanopi fire3 cluster computer](https://climbers.net/sbc/nanopi-fire3-arm-supercomputer/IMG18_7213_web.JPG)

## The details...
See the pages below for more details on this project
1. [[Hardware design and construction|Fire Cluster hardware design]]
2. [[Base software platform|software_platform]]
3. [[Container management|software_containers]]
4. IoT Protocol Emulators
* [[Modbus Emulators|iot_emulators_modbus]]
* [[OPC UA Emulators|iot_emulators_opcua]]
* [[MQTT Emulators|iot_emulators_mqtt]]
5. IoT HMI
6. Machine Learning
