Peridot tests fail if an exception is thrown at any point in it's execution, i.e setup, the test definition or tear down.

This makes assertions easy. The default DSL included with Peridot adds a callback to the native [assert](http://php.net/manual/en/function.assert.php) function to throw exceptions when an assertion fails:

```php
assert_options(ASSERT_CALLBACK, function ($script, $line, $message, $description) {
    throw new Exception($description);
});
```

However, many people prefer the use of matcher libraries that expose an interface like:

```php
expect($result)->toBe(true);
```

Peridot does not have an equivalent to this (yet), but there are tons of awesome options out there. To list a few:

* [Hamcrest](https://github.com/hamcrest/hamcrest-php)
* [Espérance](https://github.com/esperance/esperance)
* [Expectation](https://github.com/expectation-php/peridot-expectation)
* [Assert](https://github.com/beberlei/assert)
* [Verify](https://github.com/Codeception/Verify)