TLS (formerly SSL) ensures data exchange between client and server is secure.

<details>
<summary>HTTP Request Methods</summary>

- HTTP Patch request method is used for partial updates of database rows. It allows modification of a value in a row without changing its id.
- HTTP Trace request method performs a message loop-back test.
</details>

<details>

<summary>HTTP Status Codes</summary>

- **10x**: Information
- **20x**: Successful
- **30x**: Redirection
- **40x**: Client error
- **50x**: Server error
- [All list here](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)

</details>


If an entity is is **transient state**, it is not persisted to the database yet.


<details>

<summary>@Annotations</summary>

- **DiscriminatorColumn** : Defines the columns storing the subtype identifier for an inheritance
- **JoinColumn** : Specifies the foreign key in a relation
- **Id** : Primary key
- **Transactional** : Rolls back the operations in case of a failure. 
  - rollBackFor : Rollback behavior of an exception.
  - readOnly : Allows select operations only and optimizes them.
  - isolation : There are four types of isolation levels. Set like this: @Transactional(isolation = Isolation.REPEATABLE_READ). Default isolation level is "DEFAULT", which uses the default isolation level of our relational database management system. We must be careful when we switch database.
    - read uncommitted : We can read a change that some other transaction has not committed yet. Both dirty read, non-repeatable and phantom reads can happen.
    - read committed : We only see committed changes. Dirty reads are not a problem anymore, non-repeatable and phantom are. We may read the same row twice and get different results.
    - repeatable read : The only problem is phantom reads. In the re-execution of range-queries, we may get newly added or removed rows. It does not allow simultaneous access to a row at all.
    - serializable : It is the highest level of isolation. It prevents all mentioned concurrency side effects, but can lead to the lowest concurrent access rate because it executes concurrent calls sequentially.
  - propogation : Clarifies if a new transaction should be created. @Transactional(propogation = Propogation.REQUIRED)
    - required : Default propogation. Spring checks if there is an active transaction, and if nothing exists, it creates a new one. Otherwise, the business logic appends to the currently active transaction.
    - supports : Spring first checks if an active transaction exists. If a transaction exists, then the existing transaction will be used. If there isn’t a transaction, it is executed non-transactional.
    - mandatory : If there is an active transaction, then it will be used. If there isn’t an active transaction, then Spring throws an exception.
    - And a few more at [this webpage](https://www.baeldung.com/spring-transactional-propagation-isolation)


</details>


<details>

<summary>Some Important Concepts</summary>

- **SecurityFilterChain** : 
- **PasswordEncoder** : 
- **AuthenticationManager** : 
- **AuthenticationFilter** : 


</details>

<details>

<summary>Locking</summary>

- **x** : y
- **SecurityFilterChain** : 
- **PasswordEncoder** : 
- **AuthenticationManager** : 
- **AuthenticationFilter** : 


</details>
