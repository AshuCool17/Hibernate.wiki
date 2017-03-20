### Hibernate  
* ORM tool, maps classes with tables.
* Data Query & retrieval facilities.
* Open Source & Light weight.
* DB independent.
* Caching technique.
* Simplifies complex join operations.
* Performance enhancemenr in many cases due to caching.
* Automatic table generation.

Q-> Where not to use Hibernate ?  
A-> In Applications where native query is already available.  

Q-> Difference between save and persist method ?  
A-> save method returns generated id whereas persist doesn't.  

## Notes  
* If save method is invoked outside transaction, ensure calling flush() to save cascaded objects.
* update() is fired as soon as there is change in persisted object.
* load() should have default constructor to take effect.
***

## Caching in Hibernate  
DB access is a costly operation. The intention here is to minimize DB access without compromising on functionality.

## Primary level Cache  
* It is enabled by default.
* Works within the same session(Session scope).

## Secondary level Cache  
* Works within the same application(Application scope).  
* It is enabled by @Cache(usage = CacheConcurrencyStrategy.None, region="Student")  
* Verifies whether data is present in Primary level Cache, if not then will search from Secondary level Cache.  
* During load(), if the data is present in Secondary level Cache, it will load data into the Primary level Cache.  
* If data isn't present in both the cache, then only it will access the DB.
* Eg. - ehcache.  

## Session Factory  
* Holds the data of Secondary level Cache.  
* Thread-safe object.  
* 1 Session Factory object for 1 DB.  

## Session  
* Holds the data of Secondary level Cache.  
* Maintains connection between hibernate application & DB.  
* Not a Thread-safe object.  
* There can be any number of session objects in a session factory.  

## Difference between get() and load()  
| get()  | load() |
| ------ | ------ |
|Hits the DB| Doesn't hit the DB|
|Returns real not proxy object| Returns proxy object|
|Returns null if object not object| Returns ObjectNotFound Exception if object not object|
|To be used when we are unsure about the instance existence|To be used when we are sure about the instance exists|