# Azure Cosmos DB
* How to structure data in Cosmos DB collections
* Configure & partition collections
* Appreciate how it differs from designing a data model for a relational database
* Apply these concepts in the context of a real project

## Main Concepts
* Cosmos DB
* Rus : Request Units 
  * Expected performance must be provisioned - database or container 
  * Expressed in RR/s - represents the "cost" of a request in terms of CPU, memory and I/O (추상화 되어서, 5달러치의 RU/s를 청구함
  * Performance can be provisioned : 
    * at the database-level
    * at the collection-level
    * or both
  * Provisioned performance can be changed programmatically with API Calls.
  * What are Request Units (RUs)
 

## 예제 : blogging platform
* A website where users can create posts and respond to posts with comments

## Azure Portal 
* Data Explorer 
  * Database UI

## Template
* 프로젝트
  * server - node <- 백엔드
  * src - webpack <- 프론트엔드
