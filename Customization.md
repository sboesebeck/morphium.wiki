Morphium can be customized in many ways. The configuration contains several settings that might be useful for your own custom implementation.
* AggregatorClass and AggregatorFactory - used for the aggregation framework. Take a closer look here [Aggregator Framework support](https://github.com/sboesebeck/morphium/wiki/Aggregator-Framework-Support)
* ObjectMapper: If you want to implement your own mapping algorithm you'd set this to your implementation. Default is ```de.caluga.morphium.ObjectMapperImpl```
* Cache : you can define your own cache, if you want to.
* Field: MongoFields are used during querying: query.f() returns a mongoField. Here all operators are implemented. If you want an additional operator to the already existing ones, you could to this here
* IteratorClass: Used for Morphiums paged iterator. Can be customized as well
* All Writer implementations (AsyncWriter, BufferedWriter, Writer): If you want to tailor the behavior of the writer to your needs, you can set your implementation to be used by morphium. Be careful: both bufferedWriter and AsyncWriter use the Writer
* and of course: the query object itself can be replaced with your own implementation.

This makes Morphium very flexible and not only because of this feature used by a lot of huge projects.