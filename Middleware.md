# Trivia
Web servers serve static content<br>
Application servers serve dynamic content, Enterprise Edition<br>
Web container serves servlets and JSP<br>
EJB container serves EJBs and web services<br>
JMX cannot be integrated with other applications<br>
JMS can be integrated with other applications<br>
Tomcat needs standard edition<br>
WLP is tomcat with enterprise support<br>
Message broker transforms message / protocol<br>
Servlets reads header in HTTP request and populates java bean<br>
Java client connects to EJB container through RMI<br>
Web services client connects to a web service engine using SOAP over HTTP<br>
Web services client connects to a messaging engine using SOAP over JMS<br>
JMS client connects to the messaging engine over JMS<br>
EJB container connects to database using JDBC<br>
Type 4 JDBC driver - thin - connects directly to the database using native protocol<br>
Type 2 JDBC driver - thick - requires a database client<br>
XA drivers support transaction recovery<br>
Data source used to connect to database<br>
Connection factory used to connect to resources other than databases<br>
EJB - Session, Entity, Message driven<br>
301 - Permanent redirect<br>
302 - Temporary redirect
# httpd
/var/www/html is referred<br>
Server blocks to configure multiple websites, enabled by default<br>
/etc/httpd - DocumentRoot<br>
/etc/httpd/conf.d/ssl.conf

# IIS
ASP based application server

# Jboss
Runs on JDK

# nginx
## Directory / Files
/var/www/DOMAIN/html directory is referred<br>
/etc/nginx/sites-available/DOMAIN has server blocks<br>
/etc/nginx/sites-enabled/DOMAIN is used<br>
/etc/nginx/nginx.conf - server_name attribute (domain name)<br>
ssl_password_file contains information to decrypt the private key<br>
$request_uri indicates the remaining part of the request<br>
return 301 https://DOMAIN$request_uri to redirect to https, to be specified in the server block.

# tomcat
Servlet container<br>
Runs on JRE

# WAS
## Trivia
Flexible management (manage cells and apps using an admin agent) since v7<br>
Liberty profile since v8<br>
Intelligent management (to configure active / passive deployment manager), Intelligent runtime provisioning (start server components which are needed) since v8.5<br>
Cloud support since v9<br>
Base version cannot be used for clusters, licensed, unlimited CPU<br>
Express version is unlicensed, 2 CPU<br>
Network Deployment version - cluster support, Intelligent Management, LDAP support, Tivoli Access Manager support, Edge components (provide load balancing, cache proxy) support, Deployment manager, Web services gateway, Node agent<br>
Liberty profile used for lightweight admin<br>
Architecture can be standalone / federated<br>
Admin Mbeans reads/amends the XML configuration file<br>
Profiles - set of files that represents configuration. Atleast 1 is mandatory<br>
Profile type - cell, management, application server, custom<br>
Deployment manager manages node agents<br>
Cell contains 1 deployment manager<br>
Creating a deployment manager creates a cell<br>
Node - logical grouping of application server, cannot span more than 1 physical box<br>
Application server will run even if deployment manager and node agents are down.
Managed nodes use node agents to manage the web server<br>
Unmanaged nodes use IBM Http Server Admin service to manage the web server<br>
WAS admin console - 9060<br>
IHS admin console - 8008
## Directory / Files
WAS_HOME/AppServer/profiles<br>
WAS_HOME/AppServer/profiles/PROFILE/config/cells/CELL/nodes/NODE<br>
WAS_HOME/AppServer/bin/startServer to start the server<br>
WAS_HOME/AppServer/bin/stopServer to stop the server<br>
WAS_HOME/AppServer/bin/serverStatus to check the status of the server<br>
WAS_HOME/AppServer/bin/versionInfo to see the version details<br>
WAS_HOME/AppServer/bin/ProfileManagement/WCT/wct.sh to customize Toolbox
WAS_HOME/Plugins/config/WEBSERVER/plugin-cfg.xml is the config file for web server.