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

Notes
***
* If save method is invoked outside transaction, ensure calling flush() to save cascaded objects.
* update query is fired as soon as there is change in persisted object.
