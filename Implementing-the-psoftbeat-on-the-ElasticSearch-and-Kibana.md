Steps for setting up Elasticsearch and Kibana, then running the psoftbeat to start pulling metrics.

## Installing Elasticsearch/Kibana 6.7

Follow the provided standard install steps for Elasticsearch:
[https://www.elastic.co/guide/en/elasticsearch/reference/6.7/getting-started-install.html](https://www.elastic.co/guide/en/elasticsearch/reference/6.7/getting-started-install.html)

Follow the provided standard install steps for Kibana:
[https://www.elastic.co/guide/en/kibana/6.7/install.html](https://www.elastic.co/guide/en/kibana/6.7/install.html)

As an optional alternative, there is an OpenDistro version of Elasticseach/Kibana with extra services:
[https://opendistro.github.io/for-elasticsearch-docs/](https://opendistro.github.io/for-elasticsearch-docs/)

## Installing the psoftbeat monitoring software on Linux

Once you have Elasticsearch and Kibana up and running, take note of the host where it is running, specifically if you'll be running psoftbeat on a different server.

Download the latest release of psoftbeat: [https://github.com/UMN-PeopleSoft/psoftbeat/releases](https://github.com/UMN-PeopleSoft/psoftbeat/releases)

The beat monitor can be installed on a PeopleSoft server, the Elasticsearch server, or any other server that you'd prefer.  However, make sure the PeopleSoft application server's remote admin port is opened for the peoplesoft beat to connect to.

## Peoplesoft environment setup for the psoftbeat

Make sure to enable the Remote Administration configuration options on the app server and schedulers:

Example: 

    ;Set the value to 1 to enable embedded JMX agents, 0 to disable embedded JMX agents.
    Enable Remote Administration=1
    ;Port number to use for remoted administration of domain processes. All embedded JMX agents will use the
    ;port in the JMX service URL.
    Remote Administration Port=11080
    ;User name for remote administration connections
    Remote Administration UserId=admin
    ;Password for remote administration connections
    Remote Administration Password={V1.1}EKCacdef1234==

## Psoftbeat install

Untar the software in your preferred location:
tar -zxf <psoftbeat software>

In the extracted folder, you will need to setup the beat to:
* Properly connect to Elasticsearch
* Properly connect to Kibana
* Path to a Java 8 JRE (Oracle or OpenJava)
* Copy Weblogic jar file to psoftbeat folder
* Define list of Peoplesoft targets to monitor.

### Setup Elasticsearch connection

Open the psoftbeat.yml file and update the Elasticsearch connection info. If running the psoftbeat on a server other than where Elasticsearch is running, make sure to change the host.

"

    output.elasticsearch:
    # Array of hosts to connect to.
    hosts: ["localhost:9200"]

    # Enabled ilm (beta) to use index lifecycle management instead daily indices.
    #ilm.enabled: false

    # Optional protocol and basic auth credentials.
    #protocol: "https"
    #username: "elastic"
    #password: "changeme"
"

### Setup Kibana connection

Next, update the psoftbeat.yml to connect to Kibana.

"
    setup.kibana:
    # Kibana Host
    # Scheme and port can be left out and will be set to the default (http and 5601)
    # In case you specify and additional path, the scheme is required: http://localhost:5601/path
    # IPv6 addresses should always be defined as: https://[2001:db8::1]:5601
    host: "localhost:5601"
"


### Copy licensed Weblogic library to psoftbeat folder

To connect to Weblogic domain with existing T3 default setup and extra bean libraries, you will need to copy a jar file to the extracted psoftbeat folder.

From an existing Weblogic install, locate the file wlserver/server/lib/**wlthint3client.jar** file. Copy this jar to the psoftbeat folder.

### Setup Java Home and monitoring targets

Install the Java 1.8 JRE on the server if not already available.  Update the psoftbeat section in psoftbeat.yml file to the appropriate path.

    - module: psoft
    metricsets: ["stat"]
    enabled: true
    period: 30s
    hosts: ["localhost"]
    pathInventoryFile: "domainList.csv"
    pathBlackoutFile: "blackoutList.csv"
    pathExclusionFile: "exclusionList.csv"
    attribWebMetrics: "web_metric.yaml"
    attribAppMetrics: "app_metric.yaml"
    attribPrcMetrics: "prc_metric.yaml"
    **javaPath: "/psoft/admin/software/java/jdk1.8.0/jre"**

Next you'll need to setup the inventory, blackout, and exclusion files.
* The inventory file is your list of PeopleSoft domains to monitor (for web, app, and schedulers)
* The blackout file is an optional feature that will list domains or environment in a blackout.  The psoftbeat will flag these targets with a status of blackout in Elasticsearch/Kibana, so you can exclude them in any alerts.
* The exclusion list is also optional, but allows you to list domains that are normally down during off-peak times.  These will not be monitored, but can be easily removed from exclusion when you want to startup the domain for peak loads.  This allows maintaining a full inventory (domainList.csv), but control your peak cycles separately.

Every monitoring cycle (ie: 30 sec), these files are reread, so if a new domain is created and added to the domainList.csv, it will automatically start pulling metrics from the target without cycling psoftbeat.

Note, if you initially do not want to use the blackout or exclusion list, you must still created the empty files.

There are 3 sample files in the folder for the 3 csv files on how to properly format the settings.

For the domainList.csv, the fields are (space separated):
  Sample: acstst1 app cs tst main NA psapp-tst01 8.56.16 NA 22080 admin 
1. Domain Name
2. Domain Type (app, web, prc) Must be these values.
3. App Code (your preferred PeopleSoft application code, like: cs, fs, hr, ih)
4. Environment Code (your preferred env codes, like: dev, tst, qat, etc)
5. Domain Purpose (allows to isolate the purpose of a domain, ie: main or pia, ib, ren, self)
6. Server name (unique scheduler server name, ie: PSUNX, PSUNX2, etc)
7. Host Name (full host name, or short name if you have domain in search realm.  Will be used to do JMX connection)
8. PeopleTools Version
9. Weblogic Version
10. JMX port or Weblogic or the Remote Admin port on App and scheduler servers.
11. User login (ie: admin, monitor, system.  Suggest setting up the monitor user in Weblogic instead of system)
12. User password

The App code, env code, domain purpose, PeopleTools version, Weblogic version are just text values to help group target metrics based on the roles of those domains.

If you prefer to place the csv files in a shared location, you can just update the metric properties with an explicit path, ie:  "pathInventoryFile=/share/inventory/domainList.csv"
By default, the configuration assumes the csv files are in the current extracted folder.

Once, you are configured, startup the beat:

`
nohup ./psoftbeat &
`





