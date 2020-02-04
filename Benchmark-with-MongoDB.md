### Test Result:
##### VM 2cores + 8G
##### iBoxDB.Java  v2.8.3
##### MongoDB v4.0 mongodb-linux-x86_64-ubuntu1604-4.0.0,  mongodb-driver-3.8.0.jar

```sql
threadCount=100000 , batchCount=10
iBoxDB(File Mode)
Database Transaction Test: Succeeded
iBoxDB Insert:1000000  AVG:41978 objects/s
iBoxDB Update:1000000  AVG:28334 objects/s
iBoxDB Delete:1000000  AVG:54881 objects/s

iBoxDB(MemoryMappedFile Mode)
Database Transaction Test: Succeeded
iBoxDB Insert:1000000  AVG:56724 objects/s
iBoxDB Update:1000000  AVG:37917 objects/s
iBoxDB Delete:1000000  AVG:60324 objects/s

iBoxDB(InMemory Mode)
Database Transaction Test: Succeeded
iBoxDB Insert:1000000  AVG:58599 objects/s
iBoxDB Update:1000000  AVG:37145 objects/s
iBoxDB Delete:1000000  AVG:64729 objects/s

MongoDB(Default)
MongoDB Insert:1000000  AVG:30067 objects/s
```

[Test Source Code](https://github.com/iboxdb/forjava/blob/master/benchmark/BenchmarkDBTest.java)

