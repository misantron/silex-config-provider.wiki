### Basic usage

```yaml
# config/app.yml
debug: true
database:
  driver: pdo_mysql
  host: localhost
```
```php
$app = new \Silex\Application(['debug' => false]);
$app->register(new Misantron\Silex\Provider\ConfigServiceProvider(
    [__DIR__ . '/config/app.yml']
));
var_dump(
    $app['debug'], // true
    $app['database'] // ['driver' => 'pdo_mysql', 'host' => 'localhost']
);
```

### Configs merging

```yaml
# config/base.yml
debug: true
database:
  driver: pdo_sqlite
  host: file::memory:
  port:
```
```yaml
# config/prod.yml
debug: false
database:
  driver: pdo_mysql
  host: db.instance.host
  port: 3305
```
```php
$app = new \Silex\Application();
$app->register(new Misantron\Silex\Provider\ConfigServiceProvider(
    [
        __DIR__ . '/config/base.yml',
        __DIR__ . '/config/prod.yml',
    ]
));
var_dump(
    $app['debug'], // false
    $app['database'] // ['driver' => 'pdo_mysql', 'host' => 'db.instance.host', 'port' => 3305]
);
```

### Placeholders replacement

Each string surrounded by `%` symbol will be replaced by values from replacement dictionary.
```php
// config/app.php
return [
    'debug' => true,
    'cert.root' => '%cert_root%',
];
```
```php
$app = new \Silex\Application();
$app->register(new Misantron\Silex\Provider\ConfigServiceProvider(
    [__DIR__ . '/config/app.json'],
    [
        'cert_root' => '/opt/cert', // value for replacement
    ]
));
var_dump(
    $app['debug'], // true
    $app['cert.root'] // '/opt/cert'
);
```

### Environment variables

```bash
# .env
APP_DEBUG=false
```
```yaml
# config/app.yml
debug: '%env(string:APP_DEBUG)%'
```
```php
$app = new \Silex\Application(['debug' => true]);
$app->register(new Misantron\Silex\Provider\ConfigServiceProvider(
    [__DIR__ . '/config/app.yml']
));
var_dump($app['debug']); // false
```

### Config key aliases

### Mixed config types