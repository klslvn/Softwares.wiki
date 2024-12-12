Web servers serve static content.<br>
Application servers serve dynamic content, Enterprise Edition.

Tomcat runs on JRE.<br>
JBOSS runs on JDK.

Web container serves servlets and JSP.<br>
EJB container serves EJBs and web services.

JMX cannot be integrated with other applications.<br>
JMS can be integrated with other applications.

Tomcat needs standard edition.<br>
WLP is tomcat with enterprise support<br>

Message broker transforms message / protocol<br>
Servlets reads header in HTTP request and populates java bean

Java client connects to EJB container through RMI<br>
Web services client connects to a web service engine using SOAP over HTTP<br>
Web services client connects to a messaging engine using SOAP over JMS<br>
JMS client connects to the messaging engine over JMS<br>
EJB container connects to database using JDBC

Type 4 JDBC driver - thin - connects directly to the database using native protocol<br>
Type 2 JDBC driver - thick - requires a database client

XA drivers support transaction recovery

Data source used to connect to database<br>
Connection factory used to connect to resources other than databases

# httpd
/var/www/html is referred

# tomcat
Servlet container

# WAS
## Trivia
Liberty profile since v8<br>
Cloud support since v9<br>
Intelligent management since v8.5<br>
Base version cannot be used for clusters, licensed, unlimited CPU<br>
Express version is unlicensed, 2 CPU<br>
Network Deployment version - cluster support, Intelligent management, LDAP support, Tivoli Access Manager support, Edge components support, Deployment manager, Web services gateway, Node agent<br>
Liberty profile used for lightweight admin<br>
Architecture can be standalone / federated<br>
Admin Mbeans reads/amends the XML configuration file<br>
Profiles - set of files that represents configuration