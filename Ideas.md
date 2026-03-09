# Ideas

Here is just a list on all the ideas I have for the project.

* the id is saved in an int value, since int's are are unsigned the max value is around 8GB of index data. We might implement our own List data structure that accepts longs. What about concurrency with this structure?
* implementing a socket server that accepts db requests
* implementing a queue that stores the db requests to make the server more stable
* implementing concurrent system  - it needs to run on more than one core. 
* thinking about some kind of a ledger as build-in backup.
* thinking about shards to share data over more than one server
* thinking about clusters that have redundant data
* all communications should be secure - thinking about public and private key pairs
* thinking about indexing numerical data by default - it uses more RAM, however the access with a where clause will be very fast
* using unmanaged memory to have faster access to the memory - use Memory interface instead of ByteBuffer
* accessing the next sequentiell id we need to save the last used id in the table. Do we store ids of rows that were deleted, so we can re-use them quickly? 
