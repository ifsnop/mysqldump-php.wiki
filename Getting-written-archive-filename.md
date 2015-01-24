If you want to perform post operations on your compressed dump after it was created, you can retrieve the written compressed archive filename using the getFilename() method :

```php
$settings = array(
    'compress' => Mysqldump::GZIP
);

$dump = new Mysqldump($db, $username, $password, $host, $type, $settings);
$dump->start('dump.sql');
echo $dump->getFilename(); // dump.sql.gz
```