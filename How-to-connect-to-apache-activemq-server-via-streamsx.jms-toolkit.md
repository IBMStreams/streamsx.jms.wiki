# How to connect to Apache ActiveMQ with IBM Streams streamsx.jms toolkit.

### 1- Download and install Apache ActiveMQ 5.15.10 Release.

Open this link 

https://activemq.apache.org/activemq-5015010-release

login as root

```
mkdir -p /opt/apache/activemq
cd /opt/apache/activemq
wget https://archive.apache.org/dist/activemq/5.15.10/apache-activemq-5.15.10-bin.tar.gz
tar -xzvf apache-activemq-5.15.10-bin.tar.gz
```

Add the following lines to your .bashrc

```
# BEGIN ActiveMQ settings
export JAVA_HOME=/opt/ibm/java-x86_64-80
export ACTIVEMQ_HOME=/opt/apache/activemq/apache-activemq-5.15.10
export STREAMS_MESSAGING_AMQ_HOME=$ACTIVEMQ_HOME
export ACTIVEMQ_BASE=$ACTIVEMQ_HOME
export ACTIVEMQ_CONF=$ACTIVEMQ_BASE/conf
export ACTIVEMQ_DATA=$ACTIVEMQ_BASE/data
export ACTIVEMQ_TMP=$ACTIVEMQ_BASE/tmp
export PATH=$PATH:$JAVA_HOME/bin:$ACTIVEMQ_HOME/bin
```
Save the .bashrc file and source it.
```
source .bashrc
```

### 2- Start the Apache ActiveMQ Java-based message broker.
```
activemq start
activemq status
INFO: Loading '/opt/apache/activemq/apache-activemq-5.15.10/bin/env'
INFO: Using java '/opt/ibm/java-x86_64-80/bin/java'
ActiveMQ is running (pid '6638')
```
### 3 Check the activemq status 
Open this link in your browse and login as admin (The default password is admin)
http://<your-activemq-server>:8161/admin/

### 4 make JMS SPL sample 
Now you can communicate from one IBM Streams server with Apache ActiveMQ Java message broker.
Copy the JmsWithXmlParse sample in your workspace directory.
https://github.com/IBMStreams/streamsx.jms/tree/develop/samples/JmsWithXmlParse
cd JmsWithXmlParse
and adapt the etc/connections.xml file.
Change the provider_url = "tcp://activemqserver:port" with provider_url = "tcp://<your-activemq-server>:61616"
Save the file etc/connections.xml

The SPL application uses two operators (sink and source) from streamsx.jms toolkit
```
// send the xml message to JMS server
() as ToJms = JMSSink(Converted as inPort0Alias)
{
	param
		connectionDocument : $connectionDoc ;
		connection : $connection ;
		access : $access ;
}

// receive text message from JMS server
(stream<rstring xmlData> FromJms) = JMSSource()
{
	param
		connectionDocument : $connectionDoc ;
		connection : $connection ;
		access : $access ;
}
```
Remove old info.xml and make the SPL application.
rm info.xml
make

### 5- submit job
Now you can submit your SPL job with:
streamtool submitjob output/application.JmsWithXmlParse.sab
The precondition is, that IBM Streams Domain and Instance are running.

### 6- Check the IBM Streams PE status with:
```
streamtool lspe

Id State   RC Healthy Resource            PID   JobId JobName                        Operators
   2 Running -  yes     streams.ibm.com 15022     1 application::JmsWithXmlParse_1 XML
   3 Running -  yes     streams.ibm.com 15024     1 application::JmsWithXmlParse_1 X
   4 Running -  yes     streams.ibm.com 15016     1 application::JmsWithXmlParse_1 Nill
   5 Running -  yes     streams.ibm.com 15017     1 application::JmsWithXmlParse_1 ToJms
   6 Running -  yes     streams.ibm.com 15015     1 application::JmsWithXmlParse_1 FromJms
   7 Running -  yes     streams.ibm.com 15014     1 application::JmsWithXmlParse_1 Converted
```
### 7- Check the activemq connections in your browser:

http://your-activemq-server:8161/admin/














