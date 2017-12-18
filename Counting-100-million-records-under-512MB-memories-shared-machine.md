##### Setting 8MB cache
```java
DB server = new DB();
server.getConfig().Config.CacheLength
         = server.getConfig().Config.mb(8);
...
db = server.open();
```

##### Counting for 100 million records and need to parallel with multi-threaded database Inserts, but under small(256MB-512MB) memory machine.

```java
    AtomicLong lastCount = new AtomicLong(0);
    boolean loading = true;
    public void cacheCount() {
        new Thread(new Runnable() {
            @Override
            public void run() {
                final long step = 10000;
                //first and last Ids
                long begin = 0;
                long end = 0;
                try (Box box = db.cube()) {
                    for (Local e
                         : box.select("from Record order by ID limit 0,1")) {
                        begin = (Long) e.get("ID");
                    }
                    for (Local e
                         : box.select("from Record limit 0,1")) {
                        end = (Long) e.get("ID") + 1;
                    }
                } 
                //counting
                while ((end + step) > begin) {
                    long tend = begin + step;
                    if (tend > end) {
                        tend = end;
                    }
                    lastCount.addAndGet(
                        db.selectCount("from Record where ID>=? & ID<?",
                            begin, tend));
                    begin += step;
                    System.gc();
                }
                loading = false;
            }
        }).start();
    }

    public String getTotal() {
        return NumberFormat.getInstance().format(lastCount.get())
                + (loading ? "(counting...)" : "");
    }
```