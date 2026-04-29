# Kotlin TableAccess Conventions

## File and Package Structure
### Package

All TableAccess classes live in the same package so they can be imported from a single location via:

```
package com.flightbooking.access
```

Flat style package access is intentional, and keeps the implementation minimal given the scope of the project. So, do not create sub-packages within the access packages.

### File Naming

File naming should always follow the following structure:

```
{Entity}TableAccess.kt - e.g. AirportTableAccess
```

### Imports

Group imports alphabetically in the following order:

```
1. Project Models
import com.flightbooking.models.Airport
...

2. Project Tables
import com.flightbooking.tables.AirportTable
...

3. Exposed DSL
import org.jetbrains.exposed.sql.SelectAll
...

4. Other libraries (Java Standard Library)
import java.time.Instant
...
```

DO NOT import anything that you will not use.

### Class Structure and Function Order

Functions inside each TableAccess file should adhere to the following structure:

```
1. Read  - all records             - getAll()
2. Read  - primary key             - findById()
3. Read  - by attribute/filter     - getByAttribute(), searchAirports()
4. Read  - compute/derived         - getAirportByOriginCode()
5. Write - create                  - create{Entity}()
6. Write - update                  - updateByAttribute()
7. Write - delete                  - deleteById()
```

Reads should always come before writes, and updates should always come before deletes - helpfully positions all the most used stuff at the top.

### Naming Conventions

```
getAll()         - returns every row List<{Entity}>
findById()       - return {Entity}?
findByX()        - returns filtered row List<{Entity}>
getByAttribute() - returns filtered row List<{Entity}>
searchX()        - returns filtered row List<{Entity}>
createX()        - returns Boolean on DB transaction
updateX()        - returns Boolean on DB transaction
upsertByX()      - return Boolean on DB transaction
deleteById()     - return Boolean on DB transaction                
```

It is fine for functions within the class to return NULL values. The caller should always be responsible for dealing with the NULL cases. Empty lists are also to be considered NULL by caller - or processed by function and return NULL instead.

### Transaction Style

Preferred single form expression for transaction based functions, to avoid clutter:

```
// Preferred
fun getAll(): List<Airport> = transaction {
    AirportTable.selectAll().map { it.toAirport() }
}

// Not preferred
fun getAll(): List<Airport> {
    return transaction {
        AirportTable.selectAll().map { it.toAirport() }
    }
}
```

Never nest transactions, this causes awful bugs by Exposed DSL.

### Write Functions

Return Boolean - true on success of transaction, and false otherwise.
Do not write SQLite queries inline, let the DSL handle all queries.
Accept nullable parameters where columns are nullable.

### Comments

Comments should follow KDocs standards outlined at [KDocs - KOTLIN](https://kotlinlang.org/docs/kotlin-doc.html)

Comments should be descriptive.
If adding a comment, seek to write _why_ and not _what_.
DO NOT leave TODOs in the comments.


