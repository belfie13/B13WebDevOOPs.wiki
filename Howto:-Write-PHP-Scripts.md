# Howto: Write PHP Scripts


## Passing parameters to your script via command line

**@see** [How to pass parameters to your PHP script via the command line](https://www.igorkromin.net/index.php/2017/12/07/how-to-pass-parameters-to-your-php-script-via-the-command-line/)

Note that if [register\_argc\_argv][] is disabled (set to false) in *php.ini*, these methods will not work.

```php
    // A PHP script to show the command line arguments that were passed to it...
    if (isset($argc))
        for ($i = 0; $i < $argc; $i++)
            echo "Argument #" . $i . " - " . $argv[$i] . "\n";
    else
        echo "argc and argv disabled\n";
```

To pass command line arguments to the script

```zsh
php script.php value1 value2
```


Output
```
Argument #0 - script.php
Argument #1 - value1
Argument #2 - value2
```


### Short Parameter Names


### Long Parameter Names


***


# References
[register\_argc\_argv]: https://php.net/manual/en/ini.core.php#ini.register-argc-argv "Go to http://php.net/manual/en/ini.core.php#ini.register-argc-argv"