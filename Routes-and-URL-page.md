## Usage

### currentPage()

> Returns the current page.

URL at the moment
http://yousite.dev/en/dashboard/setup

```php
echo currentPage();
// return
// dashboard/setup

```

URL at the moment
http://yousite.dev/en/dashboard

```php
echo currentPage();
// return
// dashboard

```

***

### currentPageWithoutLocale()

> Returns the current page, independent of locale.

URL at the moment
http://yousite.dev/en/dashboard/setup

```php
echo currentPageWithoutLocale();
// return
// dashboard/setup

```

***

### switchLocale(string $locale)

> Switches the current locale.

URL at the moment
http://yousite.dev/en/dashboard

```php
echo switchLocale(‘pt’);
// return
// /pt/dashboard

```

```php
echo switchLocale(‘en’);
// return
// /en/dashboard

```

Example
```php
$url = switchLocale('pt');
echo url($url);
// http://yousite.dev/pt/dashboard

```

 * [url function documentation](https://laravel.com/docs/5.6/helpers#method-url)

***

### locales()

> Provides all available locales.

```php
array:2 [▼
  "en" => array:4 [▼
    "name" => "English"
    "script" => "Latn"
    "native" => "English"
    "regional" => "en_GB"
  ]
  "pt" => array:4 [▼
    "name" => "Portuguese"
    "script" => "Latn"
    "native" => "português"
    "regional" => "pt_PT"
  ]
]
```

***

### locale(?string $locale = null)

>Returns the current locale if the locale parameter is null. Otherwise, it sets the application locale.

URL at the moment
http://yousite.dev/en/dashboard

```php
echo locale();
// en
```

```php
echo locale('pt');
// pt
```

```php
echo locale('en');
// en
```