### Test Result:

**VM 2cores + 8G**

**iBoxDB.Java v2.15**

**mysql-8.0.19-linux-x86_64-minimal , mysql-connector-java-8.0.19.jar**


```sql
threadCount= 100,000 batchCount= 10 

iBoxDB
Database Transaction Test: Succeeded
iBoxDB Insert: 1,000,000 AVG: 47,016 objects/s 
iBoxDB Update: 1,000,000 AVG: 25,558 objects/s 
iBoxDB Delete: 1,000,000 AVG: 42,714 objects/s 

MySQL
Database Transaction Test: Succeeded
MySQL  Insert: 1,000,000 AVG: 5,514 objects/s 
MySQL  Update: 1,000,000 AVG: 5,109 objects/s 
MySQL  Delete: 1,000,000 AVG: 6,044 objects/s 
```


[Test Source Code](https://github.com/iboxdb/forjava/blob/master/benchmark/BenchmarkDBTestMySQL.java)

