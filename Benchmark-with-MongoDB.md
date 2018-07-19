#### VM 2cores + 8G, Ubuntu 18.04, Results:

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