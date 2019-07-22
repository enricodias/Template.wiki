The ```reload``` function reloads a file from memory. It prevents reading the same file from the filesystem in loops.

```php
$Template = new Template('head.tpl');

for ($i = 0; $i < 10, ++$i) {
    $Template->reload('row.tpl');
    $Template->replace('RowNumber', $i);
}

$Template->reload('footer.tpl');

echo $Template;
```