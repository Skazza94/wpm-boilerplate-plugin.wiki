### Access a Service Instance

```php
$service = app('serviceId');
/* For example */
$service = app('config'); /* Will return the Config Service Instance. */
```

Of course you need to know the Service Identifier, current identifiers are:
- **config**: Config Service
- **cache**: Cache Service
- **cron**: Cron Service, this should not be used outside the Cron Tasks registration
- **env**: Environment Service, uses DotEnv
- **filesystem**: Filesystem Service
- **l10n**: Localization Service
- **url**: Url Service, WordPress specific
- **view**: View Service
- **wp**: WordPress Service, almost useless now