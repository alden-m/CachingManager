# Caching Manager (.NET Core 2.0)

A wrapper library for `Microsoft.Extensions.Caching.Memory.MemoryCache` targeting .NET Core 2.0. It lets you create multiple `MemoryCache` instances and manage them all in one central place: `CacheManager`.

## Build Server

[![Build status](https://ci.appveyor.com/api/projects/status/a3uxxqdk0e6incv1?svg=true)](https://ci.appveyor.com/project/almez/cachingmanager-kw9tl)

## NuGet Package

Available as a NuGet package, updated after each successful build (continuous integration).

Package: https://www.nuget.org/packages/CachingManager

```
PM> Install-Package CachingManager
```

## Quick Start

### Create a new cache instance

```csharp
using CachingManager;

var cache = CacheFactory.CreateCache<User, int>("Users cache", 10 * 1024);
```

### Cache and retrieve an object

```csharp
var user = new User() { Id = 10, Name = "Alden" };

cache[user.Id] = user;

var cachedCopy = cache[user.Id];
```

### List existing caches

```csharp
List<ICache> caches = CacheManager.Instance.ListCaches();

foreach (var cache in caches)
{
    // clear cache
    cache.Clear();

    // cache properties
    string name = cache.Name;
    long sizeLimit = cache.SizeLimit;
}
```

### Clear all caches

```csharp
CacheManager.Instance.ClearAll();
```

## Contributing

Contributions are welcome. You can reach me at [me@aldenmenzalji.com](mailto:me@aldenmenzalji.com).

## Author

* **Alden** - [https://github.com/alden-m](https://github.com/alden-m)

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
