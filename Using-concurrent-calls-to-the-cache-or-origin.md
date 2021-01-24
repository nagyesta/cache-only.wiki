Since `v1.1.0`, Cache-Only allows us to use the async variants of 
[PartialCacheSupport](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/transform/concurrent/AsyncPartialCacheSupport.java) and 
[BatchServiceCaller](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/raw/concurrent/AsyncBatchServiceCaller.java).

These are augmenting their sync counterparts using the methods of [ConcurrentOperationSupport](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/core/conurrent/ConcurrentOperationSupport.java) which allow you to define
the timeout you wish to use and the `ForkJoinPool` that will allow convenient parallel calls to the cache or origin.

It is strongly recommended to use sensible timeouts and pool configuration as a wrong settings can cause bottlenecks.

After setting up these, the only additional step you need to take is to create your template from the
[ConcurrentCacheServiceTemplate](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/core/conurrent/ConcurrentCacheServiceTemplate.java) 
class instead of the default implementation.

You can find a complete example in the [Parcel tracker](https://github.com/nagyesta/cache-only/wiki/Example:-Parcel-tracker) example.