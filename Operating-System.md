### Definition
Topology - schematic representation of a network including its nodes and connecting lines.<br>
Protocol - rules and conventions for communication between network devices.<br>
Packet - basic unit of information in a network transmission.<br>
Authentication - process of identifying an individual.<br>
Authorization - process of giving permissions.<br>
Vulnerability - flaw in a system that can leave it open to attack.<br>
Contingency plan - course of action to a future event that may or may not occur.

### Environment Variables
UID is the user ID<br>
PS1 is Prompt String

### Files
/etc/resolv.conf to refer to the DNS server<br>
/etc/hostname to refer to the name of the host<br>
/etc/nsswitch.conf - host lookup sequence

### Special variables
% in sudoers file is a group<br>
!$ - Event designator - last argument in the previous executed command<br>
&> - to redirect both standard output and standard error

### Trivia
UID of root user is 0<br>
Only root can start any services within port 1024<br>

File name can start with an underscore.<br>
Variable name cannot start with an underscore.

Zombie process uses memory without users<br>

Name server - to identify the DNS server<br>
Search server - to identify the host only by its name and not FQDN

Virtual Private Server share resources<br>
Dedicated server has guaranteed resources

Free BSD use tcsh<br>

| Attribute | Windows | Linux |
|:---|:---|:---|
|Value|%VARIABLE%|$VARIABLE|
|Network|NAT|Bridge|
|Host file|C:/Windows/System32/drivers/etc/hosts|/etc/hosts|

|  | Fedora | Debian |
|:---|:---|:---|
|Package Manager|yum|apt|
|System Manager|systemctl|service|


### Utilities

| Package | Utilities | Comment
|:---|:---|:---|
|iputils-ping|ping||
|procps|ps||
|apt-transport-https||To connect to https|
