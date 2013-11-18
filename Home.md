### Supported Types
    boolean 
    Boolean
    byte 
    Byte
    char 
    Character
    short 
    Short
    int 
    Integer
    long 
    Long
    float
    Float
    double
    Double
    UUID
    Date
    //dynamic length @BoxLength(len)
    BigDecimal
    BigInteger
    String

    //Non-Indexable
    byte[]
    HashMap<String,Object>
    Object[]


### Query
 <nowiki>
 from [table] where [condition] order by [field1] desc,[field2] limit [0,10]  

 [Condition:]  == != < <= > >= & | ( )

 [IFunction:] =[F1,F2,F3]
 </nowiki>

     //query
     box.select( Member.class, "from Member");
     //query load to memory first, start with *
     box.select( Member.class, "*from Member");   

### License
  [ms-pl](http://opensource.org/licenses/MS-PL)
 
### More
   [iBoxDB.JAVA](https://github.com/iboxdb/forjava)

   [iBoxDB.NET](http://iboxdb.codeplex.com/)
 