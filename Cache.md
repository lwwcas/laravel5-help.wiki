## Usage

### cacheKey(string $key, int $minutes = 10080, $callback = null, $anonFunc = null)

> It checks if the cache exists, if it does not exist it creates the cache, if it exists it rewrites the data.

Examples
```php
cacheKey('user.profile.photo', 10080, $user->photo);
```

```php
cacheKey('user.list.likes', 360, function () {
    return User::likes->get();
});
```

* [Cache laravel documentation](https://laravel.com/docs/5.6/cache#cache-usage)

***

### cacheKeyRemove(string $key)

> Remove cache

Examples
```php
cacheKeyRemove('user.profile.photo');
```