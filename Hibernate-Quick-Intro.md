### Hibernate  
* ORM tool, maps classes with tables and Java DT to SQL DT.
* Data Query & retrieval facilities.
* Open Source & Light weight.
* DB independent.
* Caching technique.
* Simplifies complex join operations.
* Performance enhancement in many cases due to caching.
* Automatic table generation.
***

## Caching in Hibernate  
DB access is a costly operation. The intention here is to minimize DB access without compromising on functionality.

## Primary level Cache  
* It is enabled by default.
* Works within the same session(Session scope).

## Secondary level Cache  
* Works within the same application,objects across multiple sessions(Application scope).  
* It is enabled by @Cache(usage = CacheConcurrencyStrategy.None, region="Student")  
* Using xml, the same can be achieved by  
`<property name="hibernate.cache.use_second_level_cache">true</property>`
* Verifies whether data is present in Primary level Cache, if not then will search from Secondary level Cache.  
* During load(), if the data is present in Secondary level Cache, it will load data into the Primary level Cache.  
* If data isn't present in both the cache, then only it will access the DB.
* Eg. - ehcache.  

## Session Factory  
* Holds the data of Secondary level Cache.  
* Thread-safe object.  
* 1 Session Factory object for 1 DB.  

## Session  
* Holds the data of Primary level Cache.  
* Maintains connection between hibernate application & DB.  
* Not a Thread-safe object.  
* There can be any number of session objects in a session factory.  
***

## Difference between get() and load()  
| get()  | load() |
| ------ | ------ |
|Hits the DB| Doesn't hit the DB|
|Returns real not proxy object| Returns proxy object|
|Returns NullPointerException if object not object| Returns ObjectNotFound Exception if object not object|
|To be used when we are unsure about the instance existence|To be used when we are sure about the instance exists|
|returns the object by fetching it from database or from hibernate cache|returns the reference of an object that might not actually exists.It loads the data from database or cache only when you access other properties of the object.| 

## Difference between update() and merge()   
| update()  | merge() |
| --------- | ------- |
|To edit changes| To combine changes|
|Use if we are sure that the object is in the same session| Use if we are unsure of state of the session|
|To be used if we are sure that the session does not contain an already persistent instance with the same identifier|If you want to merge your modifications at any time without consideration of the state of the session.| 

* Actually the usage of merge() methods will come into picture when ever we try to load the same object again and again into the database.


## Entity & Value Objects  
| Entity Objects| Value Objects|
| ------------- | ------------ |
|Are mutable| Are Immutable|
|Have meaning when used independently| Do not have significance without Entity Object|
|Eg. - User Object| Eg. - Address Object|  
***

## States of object  
**Transient**  
Object just created , no primary key, not associated with any session.  
**Persistent**  
If session is open and we save/retrieve the instance in DB.  
**Detached**  
If the session is closed.

## Inheritance mapping strategies  
1. Table per hierarchy
2. Table per concrete class
3. Table per subclass

## Automatic Dirty Checking  
ADC calls update() automatically on the objects that are modified in the transaction.  

## Lazy Loading
Technique in which objects are loaded on demand basis. Since Hibernate 3, lazy loading is enabled by default.  

## Notes  
* If save method is invoked outside transaction, ensure calling flush() to save cascaded objects.
* update() is fired as soon as there is change in persisted object.
* load() should have default constructor to take effect.
* @Basic -> Allows us to declare the fetching strategy for a property  
@Basic(fetch = FetchType.LAZY)  
* @Transient -> Declaring this wont persist the field save into DB, null will be saved.
* @Temporal -> saves the date field without time stamp.
***

## refresh
Re-reads the state of the given instance from the underlying database.

## evict
Remove this instance from the session cache. Changes to the instance will not be synchronized with the database.

## flush
Force this session to flush. Must be called at the end of a unit of work, before committing the transaction and closing the session. Flushing is the process of synchronizing the underlying persistent store with persistable state held in memory.

## Close
session.close() method ends the session and releases the JDBC Connection and clean up.

## Difference between clear & evict
|clear|evict|
|-----|-----|
|We can disconnect multiple objects within a session.|We can disconnect single object.|

## Question & Answers

Q-> Where not to use Hibernate ?  
A-> In Applications where native query is already available.  

Q-> Difference between save and persist method ?  
A-> save method returns generated id whereas persist doesn't.  