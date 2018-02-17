## _**Middleware-api services details**_

> Note that for now, it assumes the backend rest api running in the same machine and port 8010.

So far, the exposed resources are:

1. **GET** `/testAvailable`  : useful for checking that the rest api is up.
* sample request: `IP:8090/testAvailable `
* sample JSON response: `"Service is available"`

2. **GET** `/dataStream/availables`  : answering all the available data streams.
* sample request: `IP:8090/dataStream/availables`
* sample JSON response: `["Temperature", "Pressure", "Humidity"]`

3. **GET** `/dataStream/{name}`  : where {name} stands for the name of the data stream you want to retrieve information about.
* sample request: `IP:8090/dataStream/Temperature `
* sample response: `{"name" : "Temperature", "currentValue" : 16, "lastUpdate" : "October 7, 2017 18:25:28 {(GMT-03:00) Local Time}", "dataPoints" : [ {"timestamp" : "October 7, 2017 18:25:28 {(GMT-03:00) Local Time}", "value" : 16 } ] }`


## _**How to run the middleware-api**_

> I have temporarily added the compiled jar to the target folder, so anyone could run the app by steping at that folder and running `java -jar jar_name` on command prompt

The middleware-api is a Java SpringBoot Maven Project. In order to get the .jar to run it, you need to compile the Project thru Maven:
* Step inside _cosmos-middle-api_ folder
* Open command-line and run `mvn clean install -e` 
* Step inside _target_ folder and run `java -jar jar_name`

Alternatively you could run it as a Java Application from Eclipse IDE.

If you check at `src/main/resources` you will find the `application.properties` file containing the port on which the rest-api will be listening (i.e 8090). Of course, this is configurable.

* SpringBoot version: 1.5.9.RELEASE
* Maven version: greater than 3.3.0 
* Java version: 1.8.0_101