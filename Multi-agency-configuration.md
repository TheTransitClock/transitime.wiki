In order to run TheTransitClock with Web and API module it is important to know that there are three components that need to be running:
1. Core
2. API
3. WEB

Every application will use a property file to know the configuration.

```
          __________                 ______               _____
         |          |               |      |             |     |
         |  Core  1 | ---- RMI ---- |  API |--- REST ----| WEB |
         |__________|            |  |______|             |_____|
          __________             |
         |          |            |
         |  Core  2 | ---- RMI --|   
         |__________|               



```
The CORE is the main application. It processes the AVL data and generates the predictions. One instance of Core application is needed for each agency. 

The API relies on the Core information using RMI for communication. One instance of API can be used for more than one CORE.

The WEB application uses the API Rest interface.

In order to run the CORE, it is necessary to load the GTFS file for each CORE. The GtfsFileProcessor is used for this purpose.  




 

The steps to run multiagency are:

## Enviroment

1. Prepare database
 Create one database for each agency with sufficient permissions to create tables. 

2. Create a configuration file for each core: (in this case 2)
* Agency 01 (transitclockAgency01.properties)

```
transitclock.core.agencyId=01
transitclock.web.mapTileUrl=http://tile.openstreetmap.org/{z}/{x}/{y}.png
transitclock.modules.optionalModulesList=org.transitclock.avl.GtfsRealtimeModule
#Change it to your soruce
transitclock.avl.gtfsRealtimeFeedURI=http://localhost:2345/trip-updates
transitclock.avl.minLatitude=-40
transitclock.avl.maxLatitude=-20
transitclock.avl.minLongitude=-80
transitclock.avl.maxLongitude=-60
transitclock.autoBlockAssigner.autoAssignerEnabled=true
transitclock.autoBlockAssigner.allowableEarlySeconds=1200
transitclock.autoBlockAssigner.allowableLateSeconds=1200
transitclock.core.predictionGeneratorClass=org.transitclock.core.PredictionGeneratorDefaultImpl
transitclock.core.storeTravelTimeStopPathPredictions=false
transitclock.core.allowableNumberOfBadMatches=10
transitclock.core.layoverDistance=200
transitclock.core.distanceFromLayoverForEarlyDeparture=50
transitclock.core.allowableEarlyTimeForEarlyDepartureSecs=600
transitclock.core.allowableEarlySeconds=1200
transitclock.core.allowableLateSeconds=1200
#You need to change it to you own database
transitclock.db.dbName=DB_NAME_01
transitclock.db.dbHost=192.168.x.y
transitclock.db.dbType=mysql
transitclock.db.dbUserName=xxxx
transitclock.db.dbPassword=yyyyy
transitclock.hibernate.configFile=/ABSOLUTE_PATH_TO/hibernate.cfg.xml
```

* Agency 02 (transitclockIntercity.properties)

```
transitclock.core.agencyId=02
transitclock.web.mapTileUrl=http://tile.openstreetmap.org/{z}/{x}/{y}.png
transitclock.modules.optionalModulesList=org.transitclock.avl.GtfsRealtimeModule
#This is the one used by quick start example (Intercty)
transitclock.avl.gtfsRealtimeFeedURI=http://api.pugetsound.onebusaway.org/api/gtfs_realtime/vehicle-positions-for-agency/19.pb?key=6d665ba6-0d09-459d-b815-5388215e8b7f
transitclock.autoBlockAssigner.autoAssignerEnabled=true
transitclock.autoBlockAssigner.allowableEarlySeconds=1200
transitclock.autoBlockAssigner.allowableLateSeconds=1200
#You need to change it to you own database
transitclock.db.dbName=DB_NAME_02
transitclock.db.dbHost=192.168.x.y
transitclock.db.dbType=mysql
transitclock.db.dbUserName=xxxx
transitclock.db.dbPassword=yyyy
transitclock.hibernate.configFile=/ABSOLUTE_PATH_TO/hibernate.cfg.xml
```

* hibernate.cfg.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE hibernate-configuration SYSTEM 
"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">
<hibernate-configuration>
 <session-factory>
   <!-- Specify where database being used org.hibernate.dialect.HSQLDialect -->
   <property name="hibernate.dialect">
      org.hibernate.dialect.MySQLDialect
   </property>
   <!--  org.hsqldb.jdbc.JDBCDriver -->
   <property name="hibernate.connection.driver_class">
       com.mysql.jdbc.Driver
   </property>
   <!-- Enable full SQL logging that also shows the
        parameters being used. show_sql is not really
        useful since it duplicates the output of the SQL.
        format_sql makes sql more readable but takes up
        more space. OK for now but should disable in the
        future. use_sql_comments adds comments that might
        be nice, but again, should probably be disabled
        in the future. -->
   <property name="show_sql">true</property>
   <property name="format_sql">true</property> 
   <property name="use_sql_comments">true</property> 

   <!--  Configure the C3P0 db connection pooler. Setting any of the
         following params tells Hibernate to use this pooler. It is 
         important to use this one instead of the standard hibernate one
         because the Hibernate one is not for use in production.
         Documentation on the parameters for C3P0 can be found at
         https://community.jboss.org/wiki/HowToConfigureTheC3P0ConnectionPool
         and http://www.mchange.com/projects/c3p0/index.html#appendix_d -->
   <!-- Default min_size is 1 but want to make sure that can have at
        least a couple of db access happening simultaneously without
        having to create an additional connection. -->
  <!-- <property name="hibernate.c3p0.min_size">2</property>
   &lt;!&ndash; Default max_size is 100 but that seems excessive &ndash;&gt;
   <property name="hibernate.c3p0.max_size">20</property>
   &lt;!&ndash; Default timeout is 0s (forever) but want to reclaim connections
        if not used for more than 5 minutes so don't get too many 
        connections. &ndash;&gt;
   <property name="hibernate.c3p0.timeout">300</property>
   &lt;!&ndash; Default max_statements is 0 but since will be doing lots of logging
        of data using the same query caching some prepared statements could
        easily speed things up. &ndash;&gt;
   <property name="hibernate.c3p0.max_statements">50</property>  -->
 
   <!-- When doing lots of writes, such as logging AVL data and other
        such regularlly occurring data then want to batch the requests
        to improve efficiency. Info online indicates that a value of
        between 5 and 30 is best. So using 25. 
        NOTE: when timed where program and db running on same laptop
        setting batch_size to 25 actually hurt performance by a few
        percent. Probably much more important when db is remote and
        network traffic could bog down the thread that is writing. -->
     <property name="hibernate.jdbc.batch_size">1</property>
     <property name="default_batch_fetch_size">100</property>
     <property name="hibernate.order_inserts">true</property>
     <property name="hibernate.order_updates">true</property>
     <property name="hibernate.connection.autocommit">true</property>
     <property name="hibernate.hbm2ddl.auto">update</property>
   <!-- Configure db settings. Currently commented out because this
        can be done programmatically by HibernateUtils using
        command line arguments so that some apps, like the 
        website, can connect to multiple project dbs. But you can
        uncomment this part and set the db parameters here. -->
<!--  
  <property name="connection.driver_class">com.mysql.jdbc.Driver</property>
        <property name="connection.url">jdbc:mysql://192.168.xxx.yyyy/DB_NAME_01</property>
        <property name="connection.username">xxxxx</property>
        <property name="connection.password">yyyyy</property>
-->
   <!-- List of XML mapping files. Commented out because adding
        the classes programatically via AnnoatedClassesList so
        that when the classes change don't need to modify all
        of the hibernate config files. -->
   <!-- <mapping class="org.transitclock.modules.structures.AVLReport"/>  -->
   <mapping resource="named_queries.hbm.xml" />
  </session-factory>
</hibernate-configuration>

## Data

```

3. Populate the GTFS data

```
java -Dtransitclock.logging.dir=/tmp -jar GtfsFileProcessor.jar -c transitclockAgency01.properties -storeNewRevs -skipDeleteRevs  -gtfsZipFileName Agency1.zip
```

```
java -Dtransitclock.logging.dir=/tmp -jar GtfsFileProcessor.jar -c transitclockIntercity.properties -storeNewRevs -skipDeleteRevs  -gtfsZipFileName Intercity.zip
```

4. Create API key.

In order to access the CORE information through the API a key is needed. This is done by the next command. Notice that you might have more than one key. It is intended to be per application.

```
java -jar CreateAPIKey.jar -c transitclockAgency01.properties -d appFooDesc -e foo@foo.org -name appFooName -p 1233 -u www.foo.org
``` 
This will be store in the table "ApiKeys". This table is accessed directly by the API.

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


