**Sensor**

The sensor is a standalone application that communicates with the Monitor using the REST interface. A sensor in the first message is recorded in the Monitor state your host name and is given a unique ID used to identify the sensor in communication Sensor - Monitor (stored in the file). Then the sensor at specified intervals using the POST sends the measurement contains the CPU, RAM, and hard drive. The sensor is programmed in Java SE libraries using metrics to facilitate reading.

**Monitor**

Monitor is a server hosting the REST services for other applications of the project. Stores the information in the database of sensors and their readings. Its task is also to service client requests. Monitor aggregates sensor readings in the measurements made and saves them to the database. Created using loopback framework for Node.js.

**Customer**

_Client 1_: Web application for viewing readings. Communicates with the Monitor using the REST interface. Each message on resources must contain the token used for user authentication, obtained using the login. The user has the ability to view recorded sensors, all the readings of simple and complex (and to present them in the chart), search them based on metrics, host, and the date of measurement (set period of time), and the removal of measurements made created. The application has to date complement the new readings provided by the sensors. Created using AngularJS framework.

_Client 2_: console application by writing 10 busiest sensors along with the most current readings metrics, sorted after loading. The application takes into account changes in the list of sensors (if sensor within x seconds sends the measurement is considered to be closed) and supports multiple monitors. Communicates with the Monitor as Client 1.

**Archive measurements**

MongoDB database that holds the simple and complex measurements and a list of users and sensors.