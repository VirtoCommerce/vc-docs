# Overview

Caching is one of the most effective ways to improve website performance. At Virto Commerce, we have used a number of different ways to cache application data to reduce the load on external services and the database, and to minimize application latency when processing API requests. This article describes the technical details and the best caching practices we use in our Platform.

## Cache-aside pattern overview

We chose [Cache-Aside](https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside) as the main pattern for all caching logic because it is very simple and straightforward to implement and test.  

The pattern enables applications to load data on demand:

1. When we need specific data, we first try to get it from the cache.
1. If the data is not in the cache, we get it from the source. 
1. Then the data is added to the cache. Next time, this data will be returned from the cache.

![Cache Aside pattern chart](media/01-cache-aside-pattern.png){: style="display: block; margin: 0 auto;" width="600"}

This pattern improves performance and also helps maintain consistency between the data held in the cache and data in the underlying storage.

For more information on why we do not use distributed cache and how we improved the performance of the B2B eCommerce Platform in the Platform code, read the [article](https://virtocommerce.medium.com/how-we-improved-the-performance-of-b2b-ecommerce-platform-by-data-caching-in-azure-cloud-71b27995066c).

## IMemoryCacheExtensions by Virto Commerce

[IMemoryCacheExtensions](https://github.com/VirtoCommerce/vc-platform/blob/master/src/VirtoCommerce.Platform.Core/Caching/MemoryCacheExtensions.cs) by Virto Commerce:

* Ensure that cached delegates (cache misses) are called only once, even if multiple threads access the cache concurrently under race conditions. 
* Provide a more compact syntax for client code.

The code with a our extension looks as follows:

``` csharp linenums="1" hl_lines="4 5 7"
  public object GetDataById(string objectId)
  {
      object data;
      var cacheKey = CacheKey.With(GetType(), nameof(GetDataById), id);
      var data = _memoryCache.GetOrCreateExclusive(cacheKey, cacheEntry =>
          {
            cacheEntry.AddExpirationToken(MyCacheRegion.CreateChangeToken()); 
            return this.GetObjectFromDatabase(objectId);
          });
      return data;
 }
```

### Cache key generation
`CacheKey` (line 4 in the above code), a special static class, provides a method for generating:

* Unique string cache keys according to the arguments, type, and method of the information being transferred:

    ``` csharp
    CacheKey.With(GetType(), nameof(GetDataById), "123"); /* => "TypeName:GetDataById-123" */
    ```

* Cache keys for complex object types. Most of the Platform types are derived from the `Entity` or `ValueObject` classes: `Entity` for domain types with an identity, `ValueObject` for the DDD value-object pattern, identity-less types compared by their property values (for example, Money, Address). They implement the `ICacheKey` interface that contains the `GetCacheKey()` method. It can be used for cache key generation:

    ``` csharp
    class ComplexValueObject : ValueObject
    {
        public string Prop1 { get; set; }
        public string Prop2 { get; set; }
    }

    var valueObj = new ComplexValueObject { Prop1 = "Prop1Value", Prop2 = "Prop2Value" };
    var data = CacheKey.With(valueObj.GetCacheKey());
    //cacheKey will take the "Prop1Value-Prop2Value" value
    ```

### Thread-safe caching and avoiding race conditions
The `MemoryCache.GetOrCreateExclusive()` method (line 5 in the above code) calls a thread-safe caching extension. It guarantees that the cacheable delegate (cache miss) should run only once in a multiple thread race:

``` csharp 
 public void GetOrCreateExclusive()
        {
            var sut = new MemoryCache();
            int counter = 0;
            Parallel.ForEach(Enumerable.Range(1, 10), i =>
            {
               var item = sut.GetOrCreateExclusive("test-key", cacheEntry =>
                {
                    cacheEntry.SlidingExpiration = TimeSpan.FromSeconds(10);
                    return Interlocked.Increment(ref counter);
                });
               Console.Write($"{item} ");
            });
        }
```

This will output the following:

```
1 1 1 1 1 1 1 1 1 1
```

An asynchronous version of this extension method, `MemoryCache.GetOrCreateExclusiveAsync()`, is also available.

### Cache expiration and eviction

The `CancellationTokenSource` object (line 7 in the above code) is associated with the cache data and a strongly typed cache region. It allows multiple cache entries to be cleared as a group (see [ASP.NET Core Memory Cache Dependencies](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory?view=aspnetcore-3.1#cache-dependencies)).

!!! warning
    We intentionally disable inheritance for cached entry expiration tokens and time-based expiration settings. If a cached entry is used to create another, the child will copy the expiration settings of the parent entry and cannot expire by manually removing or updating the parent entry. This leads to unpredictable side effects, and it is difficult to maintain and debug such cache dependencies.

We avoid manual control of the cached data lifetime in our code. The Platform has a special `CachingOptions` object that contains the settings for **Absolute** or **Sliding** lifetimes for all cached data (see below).

We can always keep the cache updated and evict modified data from it explicitly thanks to the **Clean architecture** and the **Bounded** contexts. Each boundary controls all read and change operations for the data belonging to the domain.

## Strongly typed cache regions

The Platform supports the strongly typed cache regions construct. It is used:

* To control a set of cache keys. 
* To provide the tools to evict grouped or related data from the cache to keep the latter consistent. 

To define your own cache region, derive it from `CancellableCacheRegion<>`. Then use the `ExpireRegion` method to remove all keys within a single region:

``` csharp
  //Region definition
  public static class MyCacheRegion : CancellableCacheRegion<MyCacheRegion>
  {    
  }

  //Usage
  cacheEntry.AddExpirationToken(MyCacheRegion.CreateChangeToken()); 

  //Expire all data associated with the region
 MyCacheRegion.ExpireRegion();
```

A special `GlobalCacheRegion` can be used to expire all cached data of the entire application:

``` csharp
 //Expire all cached data for entire application
 GlobalCacheRegion.ExpireRegion();
```

## Caching null values

By default, the Platform caches null values. If you choose to use negative caching, change this default behavior by passing the value `false` to `cacheNullValue` in the `GetOrCreateExclusive` method:

``` csharp
 var data = _memoryCache.GetOrCreateExclusive(cacheKey, cacheEntry => {}, cacheNullValue: false);
```

## Cache settings

![Readmore](media/readmore.png){: width="25"} [Cache configuration](02-cache-configuration.md)

## Cache metrics

Platform 3.1082.0 and higher reports cache lookups through the `VirtoCommerce.Platform.Caching` meter in `PlatformMemoryCache`, `RedisPlatformMemoryCache`, and `RequestScopedCache`:

* `virtocommerce.cache.requests`: a counter of cache lookups. Tags: `cache.request.type` (`hit` or `miss`) and `cache.name`.
* `virtocommerce.cache.request.groups`: a counter of per-request outcomes for a named cache. Tags: `cache.name` and `cache.outcome` (`hit_only`, `mixed`, or `miss_only`).

`cache.name` is resolved automatically. A cache consumer calls `CacheKey.RegisterCacheName(ownerType, modelType)` once, and every lookup for that key is named with no change at the call site.

For a request that touches multiple named caches, the request's own Activity carries additional tags:

* `cache.hits` and `cache.misses`: the totals for the request.
* `cache.lookup.summary`: a bounded summary, up to 64 groups or 8 KiB.
* `cache.groups.truncated`: set when the summary was cut off.

![Readmore](media/readmore.png){: width="25"} [Export cache metrics with the OpenTelemetry module](../../Extensibility/opentelemetry.md)

## Change polling API

Client applications that keep their own cache can poll the Platform to find out when to invalidate it:

* `POST api/changes/changed-entities` takes a list of entity names and a date in `modifiedSince`, and returns the names that changed since that date.
* `GET api/changes/lastmodifieddate` returns the last modification date of the Platform data.

Starting with Platform 3.1105.0, both endpoints require the `platform:changes:read` permission. An anonymous request gets `401`, and a signed-in user without the permission gets `403`. Administrators have the permission, as they have every permission.

Grant `platform:changes:read` to the role of every client that polls these endpoints, for example:

* The API account of the legacy .NET storefront.
* Users of the vc-shell, News and Sales Rep apps, whose generated API clients call these endpoints.

!!! note
    Starting with the same version, the Platform stores a date only for entity names that it resets, for example on entity saves or `POST api/changes/changed-entities/reset`. Any other name returns the date of the last region or cache reset, or the Platform start time if there was none. After more than 10,000 distinct names are reset between region resets, the date of every name moves forward once, so polling clients refresh everything once.

## Scaling

Running multiple Platform instances, each with its own local cache, and which in turn must be consistent with the cache of other instances, can be challenging. Without solving this problem, each instance of the application will have inconsistent data, which will definitely frustrate Virto Commerce customers.

<br>
<br>
<br>


![Readmore](media/readmore.png){: width="25"} [Setting up Redis Backplane for Scaling out](03-setting-up-Redis.md)

![Readmore](media/readmore.png){: width="25"} [Caching in ASP.NET by Microsoft](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/memory?view=aspnetcore-6.0)
    
![Readmore](media/readmore.png){: width="25"} [Caching in Azure by Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/cache-aside)
    

<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../../../CLI-tools/overview">← CLI tools overview</a>
    <a href="../02-cache-configuration">Cache configuration →</a>
</div>