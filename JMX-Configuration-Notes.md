### JMX & Tomcat

Access to JMX Beans and Platform via the 

[JMX Proxy Servlet](https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html#Using_the_JMX_Proxy_Servlet)

Example Memory Use:

[http://localhost:8080/manager/jmxproxy/?get=java.lang:type=Memory&att=HeapMemoryUsage](http://localhost:8080/manager/jmxproxy/?get=java.lang:type=Memory&att=HeapMemoryUsage)

Yields (scroll to end):
<pre>
OK - Attribute get 'java.lang:type=Memory' - HeapMemoryUsage= javax.management.openmbean.CompositeDataSupport(compositeType=javax.management.openmbean.CompositeType(name=java.lang.management.MemoryUsage,items=((itemName=committed,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=init,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=max,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)),(itemName=used,itemType=javax.management.openmbean.SimpleType(name=java.lang.Long)))),contents={committed=265302016, init=134217728, max=518979584, used=64162896})
</pre>


### Setting up JMX for access via Oracle VirtualBox

See Example: **server.xml** and **setenv.sh** in repository.

Ref: [See Here](http://leranda.com/2012/02/jconsole-tomcat-and-virtualbox-nat/)


Download the Tomcat **JMX-Remote.jar** (`catalina-jmx-remote.jar`) from:

[[Tomcat Extras](http://tomcat.apache.org/download-70.cgi)](catalina-jmx-remote.jar)

and install into:

'**/usr/share/apache*/lib/catalina-jmx-remote.jar**':

Configure: '**/usr/share/apache*/conf/server.xml**':

Add the following:

```xml
<Server>
 ...
 </Host>
    </Engine>
  </Service>
  <Listener className="org.apache.catalina.mbeans.JmxRemoteLifecycleListener"
          rmiRegistryPortPlatform="10001" rmiServerPortPlatform="10002" />
</Server>
```

Also configure '**/usr/share/apache*/bin/setenv.sh**':
<pre>
JAVA_OPTS="-Xms128m -Xmx512m"
CATALINA_OPTS="$CATALINA_OPTS -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=8600,suspend=n -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Duser.timezone=GMT"
</pre>

Then Run JConsole using Port: 10001

***
## Useful Command Line Replacement for JConsole

[jmxterm](https://github.com/jiaqi/jmxterm/wiki)


## Script to List Threads and their current state via 'jstack':
<pre>
#!/bin/bash
while :
do
        jstack -l $1 |grep "$2 $3"
        sleep 1
done

</pre>

First, find the java process ID of interest:

<pre>
ps -e | grep java
</pre>

Then Run with Thread name: arg1= PID, arg2= Thread name token 1, arg=3 Thread name token 2.  

<pre>
./jstack.sh  1040 App Controller
</pre>

Yields:
<pre>
"App Controller - AFC" daemon prio=10 tid=0x0000000002925800 nid=0xfb0 in Object.wait() [0x00007ff8a84ae000]                                                                                                                                                                      
</pre>




