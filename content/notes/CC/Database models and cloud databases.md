**Relational and non relational databases**: Relational databases store entities in tables where each row is a record and each column is an attribute of the record. They enforce strict schema rule where the use of null, the length some fields and the types of those fields are explicitly defined. 
**Horizontal vs Vertical Scaling**: Vertical scaling is a way increasing the capacity of virtual machines by increasing the memory, cpu capacity and storage while horizontal scaling means adding more virtual machines when the requirement increases. Horizontal scaling is done when the connection can't be handled by the hardware of a single virtual machine. Also the price might be lower than vertical scaling.
Relational Databases are not easy to do horizontal scaling on. If the relation among tables is more star like relationship where all other entities are related through a single entity then data sharding could be implemented to do horizontal scaling.

**Non-Relational Databases**: Built on top of key-value format. They are schema less. There are different approaches to building non relational databases where some focus on **Consistency** while other focus prioritizing **Availability** or **Partition Tolerance** This is known as the **CAP** theorem.

![[Pasted image 20250602123613.png]]
No SQL systems that prioritize availability work on guaranteeing eventual consistency. 

Non Relational Data Models can be key value based, document oriented (key and value but the value a document such as json or html), columnar and graph based.

#### Key Value Model: 
The value is mostly opaque blob object. Dynamo, Riak, Apache Ignite, ArangoDB, Reddis. Advantages of Key-value model: Easier for horizontal scaling, faster queries, Simple for unstructured data (Schema Less).
**Document Oriented**: Document is a value that is mapped to a key. The document can have a schema but not strictly enforced. Examples: CouchDB, MongoDB, ArangoDB, BaseX, Clusterpoint, Couchbase, Cosmos DB, IBM Domino, MarkLogic, OrientDB, RethinkDB. 
Couch-DB is one of document oriented Non-Relational databases, has builtin server, you can use map reduce to generate views, Mango is a language used for querying. 

**Map Function**: Gets document input and returns key, value pairs. 
`map (doc) → (k’, v’)`
**Reduce Function**: Using the key value pairs from the map, the values are combined by their keys which gives list of values. The input to the reduce function is a single key and a list of values, and the output is a single key, value pair. The values are aggregated based on the logic (reduce (aggregation)) that is defined in the reduce function.

```
Documents:
{ „id“: 2, "position" : "programmer", "first_name": "James", "salary" : 100 }
{ „id“: 7, "position" : "support", "first_name": "John", "salary" : 23 }
Map:
function(doc, meta) {
if (doc.position && doc.salary) { emit(doc.position, doc.salary); }
}
Reduce:
function(_keys_, values, isRereduce) {
return sum(values);
}
```

#### The Columnar Family Model
Columns are grouped into big related column families. 
Storage is in Column Family-> Column-> value structure.

![[Pasted image 20250602140151.png]]

Casandra is one example of this implementation. 

**Column oriented databases**. Store records in a column instead of rows. Partition data into columns. suitable for time series data in data ware-houses.

![[Pasted image 20250602140823.png]]
On the idea that if you are fetching for specific column or a couple of columns, you don't the other additional columns. On the assumption that most fetching only aim to get a couple of columns for a given record instead of the all the columns of the a given record.

Characteristics of No-SQL databases: aggregate oriented, no grouping or joining needed, data are stored already pre-grouped or joined. Partitioning is easy. similar to sharding in relational databases

**Why Use Relational DataBases** ? 
Relational data bases highly optimized and consistent, with strict schema preventing mistakes and they are good as long as you data fits into one single machine.
**When to Use Non Relational Databases**: When volume of data grows to large, When the schema is not constant, when using structured documents (JSON, XML),

Storage as a Service(STaS): provider manages scaling, sharding or partitioning.

![[Pasted image 20250602142738.png]]