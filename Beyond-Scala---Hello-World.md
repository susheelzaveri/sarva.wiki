#Business Need

* Imagine you are getting a stream of events in Kafka ( coming directly from source ). We are supposed to transform / enrich them as they come in stream. So that downstream components can perform computation / action on top of it.
* If you are getting a stream of user events ( say web analytics data ), it would be of great help to have a configurable component that can read data from stream and persist key element / transformation / derviations in a store for quick access

#Concepts that would be covered

* Dynamic Binding ( for on the fly decision around what we should do with enrichment / transformation of an event )
* DB Connection ( May be Factory Implementation )
* Singleton ( I know it is straight forward in Scala )
* File system access
* Kafka consumer
* Configurable component to store state of a user / visitor, derived from stream of events. 

# Technology Choices
* Language : Scala
* Configuration Management : Spring Cloud Config / Zuul
* Patterns : Singleton, ??
* DB : Cassandra / ES
* Data Bus : Kafka / ZK


#Relevant Links

* Basics of Scala : http://www.slideshare.net/GiampaoloTrapasso/scala101-first-steps-with-scala 
* Scala Deep Dive : http://www.artima.com/pins1ed/next-steps-in-scala.html 
* Don't use Actors for Concurrency : https://www.chrisstucchio.com/blog/2013/actors_vs_futures.html