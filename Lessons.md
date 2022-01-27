# Lesson 1
## Exercise 1
An exercise was to find out what kind of domains, protocols, and devices there are: 
Domains: • smart buildings and living • smart healthcare • smart environment • smart city • smart energy • smart transport and mobility • smart manufacturing and retail • smart agriculture.

Protocols: • Message Queuing Telemetry Transport (MQTT) • ZigBee. • Bluetooth. • Extensible Messaging and Presence Protocol (XMPP) • Data-Distribution Service (DDS) • Advanced Message Queuing Protocol (AMQP) • Lightweight M2M (LwM2M) • HTTP

Devices: • “Smart” Home Devices. • Industrial Sensors. • Smart Automobiles. • Smart Cameras. • Manufacturing Robots. • Healthcare/Fitness Devices.

## Videos
Like a Bosch video: I see some problems with that it may be unnecessary to have some smart things in the video. I also see that there are a lot of opportunities for danger. A self-driving car is proven to not fully deserve trust. An oven you can turn on when you are not at home is a fire hazard. Etc.

The second video: We try to smartify everything, we put IoT in everything. Security in IoT easy?

Third video: Why esp8266? Programmability and price. You can use a lot of different programming styles for it. You can also add a lot to it if you want. Like buttons. It has power regulation itself. It is very affordable.

What is personally inspiring for you? A very small device that can do amazing things for its size. Size does not matter apparently!

What is the connection to coffee? ESP stands for Espresso. 

# Lesson 2
## Exercise 1
### Exercise description
Research IoT architecture in respect to
- Internet
- Server
- Cloud (-computing)
- Edge (-computing)
- Fog(-computing)
- Swarm
- Things
- Gateway
- Nodes

How are these concepts related/connected?
- What is the same (group them and interrelate/connect/associate the groups and maybe draw a small architecture sketch)
Examples for each of the groups

### Exercise results
Research IoT architecture in respect to:
- Internet
From group discussion: Everyone knows the internet. This is a collection of all the computers that are networked together. It is a network. The difference between the internet and the cloud is that the cloud is using the internet to communicate. Internet is the whole connection. 

- Server
'IoT Data Server is a "Data Integration Controller" consisting of highly reliable industrial computer and non-programming data integration software. It equips standard data management functions developed especially for data collection, process, saving, notice, and publishing.' Source: https://www.denso-wave.com/en/system/iot/product/server.html
From group discussion: Client-server relationship. 

- Cloud (-computing)
'Cloud computing is the delivery of different services through the Internet. These resources include tools and applications like data storage, servers, databases, networking, and software.' Source: https://www.investopedia.com/terms/c/cloud-computing.asp

- Edge (-computing)
'Edge computing is a form of computing that is done on-site or near a particular data source, minimizing the need for data to be processed in a remote data center.' Source: https://www.hpe.com/us/en/what-is/edge-computing.html
From group discussion: Edge devices are in the swarm. A sensor is in the edge or fog

- Fog(-computing)
'Decentralization and flexibility are the main difference between fog computing and cloud computing. Fog computing, also called fog networking or fogging, describes a decentralized computing structure located between the cloud and devices that produce data. This flexible structure enables users to place resources, including applications and the data they produce, in logical locations to enhance performance. Source: https://www.omnisci.com/technical-glossary/fog-computing 
From group discussion: A sensor is in the edge or fog

- Swarm
'The Swarm network is a store-and-forward system, and the satellites can store 4000 messages. Satellites transmit the customer messages to Swarm ground stations. As there is usually a station in view, messages can be sent promptly.' Source: https://swarm.space/our-technology/
From group discussion: It has something to do with AI. The thing we found is a company called swarm. Swarm is about mesh networking. Swarm has a bit more independence. Devices connected.

- Things
'A thing, in the context of the Internet of things (IoT), is an entity or physical object that has a unique identifier, an embedded system and the ability to transfer data over a network.' Source: https://internetofthingsagenda.techtarget.com/definition/thing-in-the-Internet-of-Things
From group discussion: The sensors which are connected to the nodes.

- Gateway
'Simply put, an IoT gateway is a physical device or virtual platform that connects sensors, IoT modules, and smart devices to the cloud. Gateways serve as a wireless access portal to give IoT devices access to the internet. On the surface, it may sound like a simple router, enabling communication between different protocols and devices. But IoT Gateways are sophisticated technology that does so much more, like edge-computing in particular.' Source: https://www.thalesgroup.com/en/markets/digital-identity-and-security/iot/inspired/iot-gateway
From group discussion: The device to get to the cloud, a network term.

- Nodes
'Is a sensor node deployed in the UWSN to perform some gathering of sensory information and able to communicate with other nodes in the network. This node can be accessed via Internet' Source: https://www.igi-global.com/dictionary/iot-underwater-wireless-sensor-network-monitoring/96523
From group discussion: The sensors are not necessarily a node. Sometimes everything with an IP is a node. In our context is it about the devices which have a little bit of computer power that is in the edged. The things are connected to the node.


Architecture:

![](https://github.com/maltie01/globalminor_IoT_Maltie_Ignatio/blob/d14b3457445029098ae3c8893245e538505d8b50/architecture2.png)

# Lesson 5
## Exercise 1
### Exercise description

What are the key challenges of IoT and why?
What is/are the generic solution(s) for it?
Two examples of used patterns.
[optional: Definition/relation of cloud, edge, fog.]
[optional: Two advantages of edge/fog computing.]
What are the different categories of the presented frameworks?
What are the main features of each category?
Four or more examples of applications.
Four or more examples of available tools.
Three common features
Target audience
Advantages and disadvantages


### Exercise results
What are the key challenges of IoT and why?
-Integration
-Devices need to communicate to have added value.
-Expensive
-Bad connection
-Not reliable connection

What is/are the generic solution(s) for it?
-MQTT
-CoaP
-OPC US
-They have different abstraction levels and there is not a single standard

Two examples of used patterns.
-Enterprise integration patterns
-Filtering

What are the different categories of the presented frameworks?
- data pipelines
- stream processing
- process engine

What are the main features of each category?
-Taking data from a to b
-You correlate and aggregate while the data is still in motion
-To integrate and wire together different hardware devices, sensors, APIs, and online services. 

Four or more examples of applications.
- Nifi (data pipelines)
- Cask Hydrator (data pipelines)
- IBM (stream processing)
- Sqlstream (stream processing)
- Node-red (process engine)

Four or more examples of available tools.
- This question was not formulated correctly I think.

Three common features
-open-source frameworks
-connectivity with IoT device
-web UI
-deployable at the edge
-extendable sdk's/apis

Target audience
- for developers, integration specialists, and citizen integrators

Advantages and disadvantages
- Kura: Focus on coding instead of a visual designer. You need to use Camel to compare it with node-red. Not really easy to set up and get started. 
- Camel: you can connect to many different technologies and endpoints
- Node-red: interconnecting APIs and IoT devices. Great visual designer. Great for developing in the web UI. Easy integration because of JSON string. No binaries in the end to share is a disadvantage.
-Flogo: Young framework. Similar to node-red. Light white edge application. 

# Lesson 6
## Exercise 1
### Exercise description
- What will be issued scaling (system size, number of systems,
management)?
- How can we do testing?
- What would you like to see for scaling up? (What is not so great
currently?)
- What role will play
- Simulator(-component)s?
- MQTT
- Stories?
- Think and write down 10 minutes > portfolio
- Open discussion

### Exercise results
I was busy setting the pi up again because there is a change my work environment now so I payed lots of attention during the discussion instead of doing it by myself. I did not catch all the answers, unfortunately.

What will be issues scaling (system size, number of systems,
management)?
- If the IP changes, and you have a lot of different devices you need to change all of them.
- Need for USB ports.
- Seeing the whole status of all the devices
- Remote deployment
- Security/Privacy

How can we do testing?
- Filtering patterns
- Unit testing
- Testing the components?

What would you like to see for scaling up? (What is not so great
currently?)
- I need to change the IP address several times.
- User interfaces

What role will play
   -Simulator(-component)s?
Testing
   -MQTT
We don't have to worry about other things and the MQTT is a little less heavy than HTTP. Well-tested etc. 
   -Stories?
Base for testing


Think and write down 10 minutes > portfolio

Open discussion

## Exercise 2
### Exercise description
Write down features you would like to see in an IoT framework.

### Exercise results
Write down features you would like to see in an IoT framework.
- User interfaces
- Mass deployment
- An easier way of putting the devices on electricity. Now I need a lot of USB ports. Maybe working on a battery.

# Lessons day 4-5-6-7-8
## Tasksheet/Lab exercises

For the exercises with the ESP's I would like to refer you to this document: https://github.com/maltie01/globalminor_IoT_Maltie/blob/363dc725fc37458c8c0553bd6c2577b58e890907/Exercises_tasksheet.docx

Because I also worked with Tom on the exercises I want to refer you also to his portfolio: https://github.com/Tom284/portfolio-minor-iot 