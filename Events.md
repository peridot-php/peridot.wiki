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

The following is a list of all the events that Peridot uses, and the arguments that are included with them.

###peridot.start
Fires when the Peridot application is first constructed. This event is useful for defining additional
CLI arguments and options. This is how the [watcher plugin](https://github.com/peridot-php/peridot-watcher-plugin) adds the `--watch` option to Peridot.

*Event Arguments:*
* [Environment](http://peridot-php.github.io/docs/class-Peridot.Console.Environment.html) $environment
* [Application](http://peridot-php.github.io/docs/class-Peridot.Console.Application.html) $application

###peridot.configure
Fires after the Peridot application is configured.

*Event Arguments:*
* [Configuration](http://peridot-php.github.io/docs/class-Peridot.Configuration.html) $configuration