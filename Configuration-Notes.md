
### Setting up JMX for access via Oracle VirtualBox

See Example: **server.xml** and **setenv.sh** in repository.

Ref: [See Here](http://leranda.com/2012/02/jconsole-tomcat-and-virtualbox-nat/)


Download the Tomcat **JMX-Remote.jar** (`catalina-jmx-remote.jar`) from:

[[Tomcat Extras](http://tomcat.apache.org/download-70.cgi)](catalina-jmx-remote.jar)

and install into:

'**/usr/share/apache*/lib/catalina-jmx-remote.jar**':

Configure: '**/usr/share/apache*/conf/server.xml**':

Add the following:

 `</Host>`
    `</Engine>`
  `</Service>`
  `<Listener className="org.apache.catalina.mbeans.JmxRemoteLifecycleListener"`
          `rmiRegistryPortPlatform="10001" rmiServerPortPlatform="10002" />`
`</Server>`


Also configure '**/usr/share/apache*/bin/setenv.sh**':

`JAVA_OPTS="-Xms128m -Xmx512m"`
`CATALINA_OPTS="$CATALINA_OPTS -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=8600,suspend=n -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false -Duser.timezone=GMT"`

Then Run **JConsole **using Port: **10001**




