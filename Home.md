### Getting Started
    DB db = new DB(1, "");
    db.ensureTable(Record.class, "Table", "ID");
    AutoBox box = db.open();
    //insert
    box.insert("Table", new Record(1, "Andy"));
    //select
    Record o1 = box.selectKey(Record.class, "Table", 1);
    //update
    o1.Name = "Kelly";
    box.update("Table", o1);
                                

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


### JSP WebApplication
    import iBoxDB.LocalServer.*;
    import iBoxDB.LocalServer.IO.*;
    import java.io.File; 
    @WebListener()
    public class StartListener implements ServletContextListener {
        @Override
        public void contextInitialized(ServletContextEvent sce) {
          String path = sce.getServletContext().getRealPath("/") + "DB" + File.separatorChar;
          BoxFileStreamConfig.BaseDirectory = path;
          File f = new File(BoxFileStreamConfig.BaseDirectory);
          if (!f.exists()) {
             f.mkdir();
          }
          System.out.println("DBPath=" + f.getPath());
        }
    }

### Query
 <nowiki>
 from [table] where [condition] order by [field1] desc,[field2] limit [0,10]  

 [Condition:]  == != < <= > >= & | ( )

 [IFunction:] =[F1,F2,F3]
 </nowiki>

     //query
     box.select( Member.class, "from Member");
     //query load to memory first, start with '*'
     box.select( Member.class, "*from Member");   
     //selecting tracer, start with '!'
     box.select( Member.class, "!from Member");  

### License
  [ms-pl](http://opensource.org/licenses/MS-PL)
 
### Dual Core Application Database
   [iBoxDB.JAVA](https://github.com/iboxdb/forjava)

   [iBoxDB.NET](https://iboxdb.codeplex.com/)
 