Central Perf is a Java Web App, available as a standard WAR file.

It can be deployed on any Java application server (requires a Java 7 JRE).

It supports any JDBC compatible database, but it has been only tested with HSQLDB and PostGreSQL.

Two kinds of injectors can be configured : jMeter and Gatling.

## Installing Central Perf
1. Deploy the war file to your Web application server
2. Edit the propertie file
3. Modify the following properties /WEB-INF/org/centralperf/config/centralperf.properties
If you wish, you can create a custom property file centralperf-[anything].properties to only override specfic properties. You can also extend your application server classpath to put this file out of the WebApp. Thus, you can updated the WAR file without overwritting your custom configuration.

## Useful Parameters
```
db.driver=org.hsqldb.jdbcDriver
db.url=jdbc:hsqldb:hsql://localhost/centralperf;shutdown=true;write_delay=false;sql.syntax_pgs=true;
db.login=sa
db.password=
db.sqlDialect=org.hibernate.dialect.HSQLDialect

#POSTGRESQL
#db.driver=org.postgresql.Driver
#db.url=jdbc:postgresql://localhost:5432/perop
#db.login=postgres
#db.password=postgres
#db.sqlDialect=org.hibernate.dialect.PostgreSQLDialect

# JMETER CONFIGURATION
jmeter.launcher.script.path=C\:\\centralperf\\softs\\jmeter\\bin\\jmeter.bat

# GATLING CONFIGURATION (do not put last File Separator for gatling.launcher.path)
gatling.launcher.path=E\:\\Utils\\[Perf]\\gatling-charts-highcharts-1.5.3
gatling.launcher.script.relativepath=bin\\gatling.bat

# Deployment type
# dev = all caches deactivated and full log
# prod = optimized for production or custom
server.mode=prod

```

