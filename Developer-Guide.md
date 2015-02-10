# Launch HSQLDB from Maven

You can run a HSQLDB with Maven with the following commande line into the project (in Eclipse)

`mvn -Dexec.mainClass=org.hsqldb.Server "-Dexec.args=-database.0 file:target/data/centralperf -dbname.0 centralperf" exec:java`