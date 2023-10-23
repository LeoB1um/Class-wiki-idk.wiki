1) What is bash, how is it used

Bash was made as a replacement for Borne. It is also the default shell for most Linux logins. It is generally used for automation. It can run commands in just a terminal line. This command can execute one bash command or an entire script in a .txt file. 

2) What is curl, how is it used

Curl(Client URL) is a tool that is used to transfer data over network protocols. It functions by specifying a URL as well as the data that is being sent and received over a web server. This command can let you transfer data to and from servers within a private or public network. It is great because you don't need to have a login to the website to get information from it.

3) Where are apache2 logs and what do they record

Apache2 logs are commonly located in /var/log/apache2 or /var/log/httpd. They record requests that have been handled by the Apache webserver. These logs contain requests from outside sources, responses made by the Apache servers, and internal actions made by the server. Those actions can include any emergency situations, critical conditions, and alerts made by the system.

4) How can scripting (bash scripts) help analyze apache2 logs

Computers generate a large amount of logs. This can be easily automated with bash scripts. Using these scripts you can efficiently look through thousands of logs to filter out everything you don't need. This can assist with finding errors or weaknesses in the system. This can also help you find evidence of attacks that have happened so you can understand what attack vector was used and patch that weakness. 

5) What are some of the open-source Apache log analysis tools, introduce a few and discuss their features. 

Some of the open-source Apache log analysis tools are Graylog, Sumo Logic, and, AWStats. These tools are used to make the large amount of information created by logs readable. They do this by creating GUIs that explain all of the incoming information. Greylog is unique because it is on your system. It manages all the logs coming to and from your system. Sumo Logic is unique because it is a cloud-based solution for log management. Finally, AWstats is unique because it only handles web output, and also seems to be advertising its GUI as being very user-friendly. 