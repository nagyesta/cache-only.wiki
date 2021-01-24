Since `v1.1.0`, Cache-Only allows us to use the async variants of 
[PartialCacheSupport](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/transform/concurrent/AsyncPartialCacheSupport.java) and 
[BatchServiceCaller](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/raw/concurrent/AsyncBatchServiceCaller.java).

These are augmenting their sync counterparts using the methods of [ConcurrentOperationSupport](https://github.com/nagyesta/cache-only/blob/main/src/main/java/com/github/nagyesta/cacheonly/core/conurrent/ConcurrentOperationSupport.java) which allow you to define
the timeout you wish to use and the `ForkJoinPool` that will allow convenient parallel calls to the cache or origin.

It is strongly recommended to use sensible timeouts and pool configuration as a wrong settings can cause bottlenecks.