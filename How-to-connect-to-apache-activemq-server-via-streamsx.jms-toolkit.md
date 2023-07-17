# How to connect the streamsx.jms to apache activemq server.

1- Download Apache ActiveMQ 5.15.10 Release from:
https://activemq.apache.org/activemq-5015010-release
login as root

```
mkor -p /opt/apache/activemq
cd /opt/apache/activemq
wget https://archive.apache.org/dist/activemq/5.15.10/apache-activemq-5.15.10-bin.tar.gz
tar -xzvf apache-activemq-5.15.10-bin.tar.gz
```

Add the following lines on your .bashrc
`# BEGIN ActiveMQ settings`
`export JAVA_HOME=/opt/ibm/java-x86_64-80`
`export ACTIVEMQ_HOME=/opt/apache/activemq/apache-activemq-5.15.10`
`export STREAMS_MESSAGING_AMQ_HOME=$ACTIVEMQ_HOME`
`export ACTIVEMQ_BASE=$ACTIVEMQ_HOME`
`export ACTIVEMQ_CONF=$ACTIVEMQ_BASE/conf`
`export ACTIVEMQ_DATA=$ACTIVEMQ_BASE/data`
`export ACTIVEMQ_TMP=$ACTIVEMQ_BASE/tmp`
`export PATH=$PATH:$JAVA_HOME/bin:$ACTIVEMQ_HOME/bin`

Save the .bashrc file and source it.
source .bashrc

2- Start the Apache ActiveMQ Java-based message broker.
`activemq start`
`activemq status`
`INFO: Loading '/opt/apache/activemq/apache-activemq-5.15.10/bin/env'`
`INFO: Using java '/opt/ibm/java-x86_64-80/bin/java'`
`ActiveMQ is running (pid '6638')`








