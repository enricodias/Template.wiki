The class works by loading files in memory and replacing variables delimited by ```{$``` and ```}```.

```php
$Template = new Template('/path/to/file.tpl'); // Load file.tpl
$Template->replace('var', 'Random Value');     // replace "{$var}" with "Random Value"

echo $Template;
```