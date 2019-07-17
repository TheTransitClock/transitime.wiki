## Introduction

To run TheTransitClock with the Web and API modules, there are three components that need to be running: the **Cores**, **API**, and **Web**. Each application uses a Java properties file (1 per agency) to know the database and agency configuration.

### Runtime Structure

<img width="500px" alt="Multiple cores feed into the RMI registry. The API reads data from the RMI to communicate with the cores. The Web app then communicates with the API using a REST interface." title="Multiple cores feed into the RMI registry. The API reads data from the RMI to communicate with the cores. The Web app then communicates with the API using a REST interface." src="https://user-images.githubusercontent.com/5000732/61389750-70523d80-a887-11e9-9adf-60d62eb1568e.png">

### TheTransitClock Core

The **Core** is the main application, which processes AVL and GTFS Realtime data to generate arrival predictions. One Core instance is needed per agency. To run the Core, the GTFS file for each agency must be loaded into an SQL database using the **GtfsFileProcessor** application.

### TheTransitClock API

The **API** is a Tomcat application that uses the RMI registry for communication with the Cores. Only one instance of the API is needed, and it can communicate with many cores at once.

### TheTransitClock Web

The **Web** application uses the API's REST interface, and presents useful information to users: realtime maps, reports, a list of agencies, and API tools.

## Setting up the environment

### 1. Set up an SQL database
Create one database for each agency with permissions to create tables. PostgreSQL and MySQL are recommended for using TheTransitClock.

### 2. Create all configuration files

For the example on this page, this will include 2 agencies. Each core processes data for one agency only, so there will be 2 running cores by the end of the example.

#### Agency 1: Halifax Transit (halifax.properties)

```properties
# Replace database info below with your configuration
transitclock.core.agencyId=halifax
transitclock.db.dbUserName=postgres
transitclock.db.dbPassword=DatabasePassword
transitclock.db.dbName=agency-halifax
transitclock.db.dbHost=0.0.0.0
transitclock.db.dbType=postgresql
transitclock.avl.gtfsRealtimeFeedURI=http://gtfs.halifax.ca/realtime/Vehicle/VehiclePositions.pb
transitclock.hibernate.connection.url=jdbc:postgresql://0.0.0.0:5432/agency-halifax
transitclock.hibernate.configFile=/usr/local/transitclock/config/hibernate.cfg.xml
transitclock.modules.optionalModulesList=org.transitclock.avl.GtfsRealtimeModule
transitclock.web.mapTileUrl=https://tile.openstreetmap.org/{z}/{x}/{y}.png
transitclock.web.mapTileCopyright=OpenStreetMap
transitclock.rmi.secondaryRmiPort=0
```

#### Agency 2: Tampa HART (tampa.properties)

```properties
# This is a similar configuration used by the Quick Start example (Intercity)
transitclock.core.agencyId=tampa
transitclock.db.dbUserName=postgres
transitclock.db.dbPassword=DatabasePassword
transitclock.db.dbName=agency-tampa
transitclock.db.dbHost=0.0.0.0
transitclock.db.dbType=postgresql
transitclock.avl.gtfsRealtimeFeedURI=http://api.tampa.onebusaway.org:8088/vehicle-positions
transitclock.hibernate.connection.url=jdbc:postgresql://0.0.0.0:5432/agency-tampa
transitclock.hibernate.configFile=/usr/local/transitclock/config/hibernate.cfg.xml
transitclock.modules.optionalModulesList=org.transitclock.avl.GtfsRealtimeModule
transitclock.web.mapTileUrl=https://tile.openstreetmap.org/{z}/{x}/{y}.png
transitclock.web.mapTileCopyright=OpenStreetMap
transitclock.rmi.secondaryRmiPort=0
```

#### Hibernate Configuration (hibernate.cfg.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE hibernate-configuration SYSTEM "http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">

<hibernate-configuration>
 <session-factory>
   <property name="hibernate.dialect">
      org.hibernate.dialect.PostgreSQLDialect
   </property>
   <property name="hibernate.connection.driver_class">
      org.postgresql.Driver
   </property>
   <property name="format_sql">true</property>
   <property name="use_sql_comments">true</property>
   <property name="hibernate.c3p0.min_size">2</property>
   <property name="hibernate.c3p0.max_size">20</property>
   <property name="hibernate.c3p0.timeout">300</property>
   <property name="hibernate.c3p0.max_statements">50</property>
   <property name="hibernate.jdbc.batch_size">25</property>
 </session-factory>
</hibernate-configuration>
```

### 3. Load all GTFS data

Be sure to specify the correct path to the properties file after the `-c` argument.

#### Halifax Transit

```sh
java \
  -Dtransitclock.logging.dir=/tmp \
  -cp /usr/local/transitclock/Core.jar org.transitclock.applications.GtfsFileProcessor \
  -c "/usr/local/transitclock/config/halifax.properties" \
  -storeNewRevs \
  -skipDeleteRevs \
  -gtfsUrl http://gtfs.halifax.ca/static/google_transit.zip \
  -maxTravelTimeSegmentLength 100
```

#### Tampa HART

```sh
java \
  -Dtransitclock.logging.dir=/tmp \
  -cp /usr/local/transitclock/Core.jar org.transitclock.applications.GtfsFileProcessor \
  -c "/usr/local/transitclock/config/tampa.properties" \
  -storeNewRevs \
  -skipDeleteRevs \
  -gtfsUrl http://www.gohart.org/google/google_transit.zip \
  -maxTravelTimeSegmentLength 100
```

### 4. Create API key.

In order to access Core data through the API, an API key is needed. Complete this step for each agency. The API key will be stored in the table *ApiKeys* in each agency's respective database. This table is then accessed directly by the API.

```sh
java \
  -cp /usr/local/transitclock/Core.jar org.transitclock.applications.CreateAPIKey \
  -c "/usr/local/transitclock/config/halifax.properties" \
  -n "Kris Appleseed" \
  -u "https://www.google.com" \
  -e "info@example.com" \
  -p "8005555555" \
  -d "Core access application"
```

```sh
java \
  -cp /usr/local/transitclock/Core.jar org.transitclock.applications.CreateAPIKey \
  -c "/usr/local/transitclock/config/tampa.properties" \
  -n "Kris Appleseed" \
  -u "https://www.google.com" \
  -e "info@example.com" \
  -p "8005555555" \
  -d "Core access application"
```

5. Create WebAgancy

```
java -Dhibernate.connection.url=jdbc:mysql://192.168.xxx.yyyy/DB_NAME_01 -Dhibernate.connection.username=xxxx -Dhibernate.connection.password=yyyyy -jar CreateWebAgency.jar 01  localhost DB_NAME_01 mysql 192.168.xxx.yyy:3306 dbuser dbpasswd
```
This has to be done for both agencies. Notice that the database of Agency01 is used for storing this data.

This will be store in the table "WebAgencies". This table is accessed directly by the API.

## RUNNING
6. Running the CORE

One instance per agency. In this case two.

```
java -jar -Dtransitclock.configFiles=transitclockAgency01.properties -Dtransitclock.logging.dir=/tmp   -jar Core.jar
```

```
java -jar -Dtransitclock.configFiles=transitclockIntercity.properties -Dtransitclock.logging.dir=/tmp  -Dtransitclock.rmi.secondaryRmiPort=0 -jar Core.jar
```

It is very important to specify the property transitclock.rmi.secondaryRmiPort. 0 meas random. If you are going to use some firewall between the core and API, you might want to have it fixed.


7. Running API and WEB APPs

Now it is possible to run Both WebApp and API. It might be done in Tomcat or Jetty. The important configuration is the file set in web.xml:

```xml
<context-param>
		<param-name>transitime_config_file_location</param-name>
		<!-- Set to customized properties file with db config info and such -->
		<param-value>/usr/local/transitclock/config/transitclockConfig.xml</param-value>  
</context-param>
```
This file should by like:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<transitclock>
 <db>
 <dbName>DB_NAME_01</dbName>
 <dbHost>192.168.xxx.yyyy</dbHost>
 <dbType>mysql</dbType>     
 <dbUserName>dbUser</dbUserName>
 <dbPassword>dbPasswd</dbPassword>
</db>
   
</transitclock>

```

The API should be specified through the system parameters. In tomcat:
Edit $CATALINA_HOME/bin/setenv.sh
```
export CATALINA_OPTS="$CATALINA_OPTS -Dtransitclock.apikey=XXXXX"
```

## Differences with a single Agency Environment

1. In a single Agency Environment only one property file is needed and is is specified in every execution, including tomcat environment, with the option -Dtransitclock.configFiles. Both WEB and API WEB-INF/web.xml are pointing to 
 ${transitclock.configFiles}  parameter.

1. In a single Agency Environment there is no need to set transitclock.rmi.secondaryRmiPort to zero.


