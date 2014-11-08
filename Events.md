At the heart of Peridot is an event system powered by [Événement](https://github.com/igorw/evenement). We chose Événement for it's simplicity, and it is a key player in the simplicity of Peridot plugin development.

You can leverage all of Peridot's events via a `peridot.php` file placed in the current working directory from where you run your tests, or by specifying a path to one using the `-c` or `--configuration` switches from the command line.

```php
//peridot.php
use Evenement\EventEmitterInterface;

//if peridot.php returns a function, that function will be executed.
return function(EventEmitterInterface $emitter) {
    $emitter->on('test.failed', function($test) {
        //do something with $test
    });
};
```

##Event Reference