## Summay
'aws-mock' is compliant to all AWS-SDKs provieded by Amazon (http://aws.amazon.com/tools/) as it confirms to the official WSDL. With the only a few implemented mock of ec2 interfaces along with essential  data in reponse (so far we have only implemented mock of ec2, thus below we only talk about mocking of ec2), it is proven to be working with SDKs of Java (aws-java-sdk) and Node.js (aws-javascript-sdk). Typically, for testing purpose, you can run aws-mock (or its extension) as a local web service endpoint and have your application which uses AWS-SDK points to that local endpoint and freely hypervise huge amount of mock ec2 instances. 

## Quick start
```
git clone https://github.com/treelogic-swe/aws-mock.git
cd aws-mock
gradle jettyRun
```
Now a local ec2 endpoint is available at `http://localhost:8000/aws-mock/ec2-endpoint/`.

## Customize configuration
Review the default configuration file `src/main/resources/aws-mock-default.properties` and you can override the default properties by adding your own ones to a file named *`aws-mock.properties`*, which should be put into classpath. 
#### Define your own AMIs
```
predefined.mock.ami.1=ami-11223344
predefined.mock.ami.2=ami-0f0f0f0f
```
Then you will later be able to run new mock instances upon those 2 AMIs.

#### Define your own boot time range
```
instance.min.boot.time.seconds=60
instance.max.boot.time.seconds=90
```
That makes each mock instance's boot time randomly between 1 minute and 1.5 minutes (time of pending before turning to running). 

#### Enable persistence
```
persistence.enabled=true
persistence.store.file=/path/to/your/aws-mock.save
```
With persistence enabled, on aws-mock web app re-starting, everything resumes from the point that last time you shutdown aws-mock web app. 

## Extending aws-mock
By default, in aws-mock, every mock ec2 instance is of `com.tlswe.awsmock.ec2.model.DefaultMockEc2Instance` and behaves the default way. To mock instances that emulate your own business, you probably need to 'extend' aws-mock, by creating your own web app and running your own local endpoint!
#### First of all create a new Java web application and add aws-mock dependency from Maven to it
For maven developers:
```
<dependency>
    <groupId>com.treelogic-swe</groupId>
    <artifactId>aws-mock</artifactId>
    <version>1.0.1</version>
</dependency>
```
For gradle developers:
```
compile 'com.treelogic-swe:aws-mock:1.0.1'
```
#### Create your own mock ec2 instance class
Create a new Java class, for example, `com.example.MyMockEc2Instance`, which extends `com.tlswe.awsmock.ec2.model.AbstractMockEc2Instance`, and here you can put your own business logic implementation for instances to the following overridden events:
```
public void onStarted(){/*your business logic here*/} // triggered when powered-on
public void onBooted(){/*your business logic here*/} // triggered on turning from pending to running
public void onStopping(){/*your business logic here*/} // triggered when stopping process begins
public void onStopped(){/*your business logic here*/} // triggered when stopping process finishes (powered-off)
public void onTerminating(){/*your business logic here*/} // triggered when termination process begins
public void onTerminated(){/*your business logic here*/} // triggered when termination process finishes
```
#### Override property `ec2.instance.class`
Define the overriding property `ec2.instance.class=com.example.MyMockEc2Instance` in file aws-mock.properties, which should be put in classpath. Override other necessary properties there as discussed above. 
#### Add listener for persistence to your `web.xml` (only if you enabled persistence)
```
<listener>
    <listener-class>com.tlswe.awsmock.common.listener.AppServletContextListener</listener-class>
</listener>
```
#### Finally add the servlet for mock ec2 endpoint to your `web.xml`
```
<servlet>
    <servlet-name>MockEc2EndpointServlet</servlet-name>
    <servlet-class>com.tlswe.awsmock.ec2.servlet.MockEc2EndpointServlet</servlet-class>
</servlet>
<servlet-mapping>
    <servlet-name>MockEc2EndpointServlet</servlet-name>
    <url-pattern>/ec2-endpoint/*</url-pattern>
</servlet-mapping>
```
Now run your new web application in servlet container and, in your client code, set ec2 endpoint url to such as `http://localhost:8080/yourapp/ec2-endpoint/`. You will find your client mocking ec2 instances working for your every business!

## Client side setup
#### For Java
As mentioned, simply use aws-java-sdk (http://aws.amazon.com/sdkforjava/):
```
AmazonEC2Client eC2Client = new AmazonEC2Client(new BasicAWSCredentials("foo", "bar"));
eC2Client.setEndpoint("http://localhost:8000/aws-mock/ec2-endpoint/");
// ...
```
#### For Node.js, 
Install node.js aws-sdk by running `npm install -g aws-sdk`;
And further more, endpoint for mock ec2 should be running on "/" (root context) as Amazon's node.js aws-sdk doesn't support endpoint in a directory (while java version of aws-sdk does). And of course, that is because aws-sdk is designed for accessing their own endpoints on root context (https://*.amazonaws.com/) only. 
As in the node.js examples here we use the endpoint at http://localhost:9090/ for calling interfaces on aws-mock. 
Such an endpoint working on root context (like http://localhost:9090/) could be made by proxy-pass actual backend endpoint url http://localhost:8000/aws-mock/ec2-endpoint/ to a front-end reverse proxy web server (such as Apache or Nginx).
Now you can initialize your ec2 client:
```
var AWS = require('aws-sdk');
AWS.config.update({ 
    accessKeyId : 'foo', secretAccessKey : 'bar', region : 'baz' 
});
var eC2Client = new AWS.EC2({ 
    endpoint : new AWS.Endpoint('http://localhost:9090/') 
});
// ...
```
Note that aws-mock doesn't authenticate credentials at all.

## Example Code
Look into the examples for using aws-mock which are written in Java and Node.js here: https://github.com/treelogic-swe/aws-mock/tree/checkpoint-for-1st-release/example
