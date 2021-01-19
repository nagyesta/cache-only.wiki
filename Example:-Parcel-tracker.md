This example application is inspired by the parcel tracking feature which is used by the Hungarian Post Office. The website allows users to search for 10 parcels at a time.

The imaginary example code is using a similar setup asking a question: "What if you needed to cache something similar?"

The request in this case is only a collection of Strings (parcel Ids) while the response uses objects containing both the Id and a made up status that could resemble a real delivery scenario. The rest of the parcel metadata is intentionally omitted as the caching won't really behave differently by having them but they would make the example harder to understand.

Please find the example code [here](https://github.com/nagyesta/cache-only/tree/main/src/test/java/com/github/nagyesta/cacheonly/example/parcel) and consider the following notes as hints:

* This is the origin service method we want to cache: [ParcelService#lookup(List)](https://github.com/nagyesta/cache-only/blob/v1.0.0/src/test/java/com/github/nagyesta/cacheonly/example/parcel/raw/ParcelService.java#L15)
* These are the transformers
   * for the requests: [ParcelBatchRequestTransformer](https://github.com/nagyesta/cache-only/blob/v1.0.0/src/test/java/com/github/nagyesta/cacheonly/example/parcel/transform/ParcelBatchRequestTransformer.java)
   * for the response: [ParcelBatchResponseTransformer](https://github.com/nagyesta/cache-only/blob/v1.0.0/src/test/java/com/github/nagyesta/cacheonly/example/parcel/transform/ParcelBatchResponseTransformer.java)
* The caching is turned off for this test case, therefore the related class is more or less useless
* The configuration of the batch caller (calling the origin service) is defined by [ParcelBatchServiceCaller](https://github.com/nagyesta/cache-only/blob/v1.0.0/src/test/java/com/github/nagyesta/cacheonly/example/parcel/raw/ParcelBatchServiceCaller.java)