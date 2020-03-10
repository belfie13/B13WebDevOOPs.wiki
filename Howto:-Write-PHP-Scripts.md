### [How to pass parameters to your PHP script via the command line][]

7-Dec-2017 

I've recently received some comments on a previous article I wrote about [scheduling PHP scripts using Cron][] that were asking how to pass parameters to the script. In this article I look at a number of different methods this can be done.  
  
Note that if [register\_argc\_argv][] is disabled (set to false) in *php.ini*, these methods will not work.  
  
First lets see what will 100% ***not*** work. If you're used to passing command line parameters to a PHP script in a web browser using a query parameter (and then looking it up using *$_GET*), you may be trying to do something like this...  

 Command Line

php script.php?param1=value1

  
  
Of course PHP will promptly reject this with an error like this...  

 Error

Could not open input file: script.php?param1=value1

  
  
The reason that happens is because PHP is looking for a file called ***"script.php?param1=value1"*** but the script is actually called ***"script.php"***. The file system is not a web server so it doesn't know how to handle query parameters. A different approach is required.  
  
Lets look at the 'classic' method to pass command line parameters to a script - using [$argc][] and [$argv][].  
  
Here's a PHP script that displays all of the command line arguments that were passed to it...  

 script.php

&lt;?php

if (isset($argc)) {

for ($i = 0; $i &lt; $argc; $i++) {

echo "Argument #" . $i . " \- " . $argv\[$i\] . "\\n";

}

}

else {

echo "argc and argv disabled\\n";

}

?&gt;

  
  
To pass command line arguments to the script, we simply put them right after the script name like so...  

 Command Line

php script.php value1 value2

  
  
The output produced is...  

 Output

Argument #0 - script.php

Argument #1 - value1

Argument #2 - value2

  
  
Note that the *0th* argument is the name of the PHP script that is run. The rest of the array are the values passed in on the command line. The values are accessed via the ***$argv*** array. This approach works, but it is very simplistic and doesn't play well if you're looking to transition from a query parameter way of passing in values to your script. With this approach there is no way to give names the the command line arguments being passed in.  
  

(adsbygoogle = window.adsbygoogle || \[\]).push({});

  
  
If you want to be able to assign variable names for the values being passed in, [getopt()][] is the way to do it. Lets look at a different version of the script now...  

 script.php

&lt;?php

$val = getopt("p:");

if ($name !== false) {

echo var_export($val, true);

}

else {

echo "Could not get value of command line option\\n";

}

?&gt;

  
  
Lets run this script like this...  

 Command Line

php script.php -pvalue1

  
  
The output produced is...  

 Output

array (

'p' =&gt; 'value1'

)

  
  
There are some major differences here. First with ***getopt()*** you must specify which command line argument you want to retrieve. In the case of this script, it looks for the ***"-p"*** argument, that's specified by the ***"p:"*** value passed to ***getopt()***. The colon (:) means that the parameter must have a value. If you're used to doing something like ***"script.php?p=value1"*** this is an equivalent for the command line.  
  
It's possible to pass multiple values in as well e.g.  

 Command Line

php script.php -pvalue1 -pvalue2

  
  
In this case, the value changes to an array, so it's important to check the value type before using it.  

 Output

array (

'p' =&gt;

array (

0 =&gt; 'value1',

1 =&gt; 'value2',

),

)

  
  
If you want to pass in multiple differently named parameters e.g. ***"p"*** and ***"q"***, you change the ***getopt()*** call like this...  

 script.php

$val = getopt("p:q:");

  
  
Then running the script like this...  

 Command Line

php script.php -pvalue1 -qvalue2

  
  
...produces this output...  

 Output

array (

'p' =&gt; 'value1',

'q' =&gt; 'value2',

)

  

(adsbygoogle = window.adsbygoogle || \[\]).push({});

  
  
The above way of using ***getopt()*** limits your to using single character parameter names, what if you wanted to use a parameter name like ***"name"***? This is also possible, we just change ***getopt()*** call to this...  

 script.php

$val = getopt(null, \["name:"\]);

  
  
When using long parameter names, the way that the PHP script is run changes slightly, in this case we pass the parameter like so...  

 Command Line

php script.php --name=Igor

  
  
The output is then...  

 Output

array (

'name' =&gt; 'Igor',

)

  
  
This can be expanded to multiple differently named parameters too. Passing the same named parameter multiple times also results in the value being of an array type, same as described earlier. It is also possible to pass values with a space in them by putting them in quotes.  
  
This article doesn't cover all of the possibilities with ***getopt()*** but it gives a starting point and hopefully now you can convert your script that uses the usual query parameters with ***$_GET*** to something that uses one of the approaches outlined above.  
  
-i  
  

[Skip down to comments...][]

Hope you found this post useful...

...so please read on! I love writing articles that provide beneficial information, tips and examples to my readers. All information on my blog is provided free of charge and I encourage you to share it as you wish. There is a small favour I ask in return however - engage in comments below, provide feedback, and if you see mistakes [let me know][].

If you want to show additional support and help me pay for web hosting and domain name registration, [donations][], no matter how small, are always welcome!

Use of any information contained in this blog post/article is subject to [this disclaimer][].

[Programming][], [PHP][], [Howto][]

Igor Kromin

[How to pass parameters to your PHP script via the command line]: https://www.igorkromin.net/index.php/2017/12/07/how-to-pass-parameters-to-your-php-script-via-the-command-line/
[scheduling PHP scripts using Cron]: https://www.igorkromin.net/index.php/2015/11/15/running-a-php-script-at-scheduled-times-on-a-godaddy-hosting-account-with-cron/
[register\_argc\_argv]: https://php.net/manual/en/ini.core.php#ini.register-argc-argv "Go to http://php.net/manual/en/ini.core.php#ini.register-argc-argv"
[$argc]: https://php.net/manual/en/reserved.variables.argc.php "Go to http://php.net/manual/en/reserved.variables.argc.php"
[$argv]: https://php.net/manual/en/reserved.variables.argv.php "Go to http://php.net/manual/en/reserved.variables.argv.php"
[getopt()]: https://php.net/manual/en/function.getopt.php "Go to http://php.net/manual/en/function.getopt.php"
[Skip down to comments...]: https://www.igorkromin.net/index.php/2017/12/07/how-to-pass-parameters-to-your-php-script-via-the-command-line/#comments
[let me know]: https://www.igorkromin.net/contact
[donations]: https://paypal.me/ikromin
[this disclaimer]: https://www.igorkromin.net/disclaimer
[Programming]: https://www.igorkromin.net/index.php/category/programming/
[PHP]: https://www.igorkromin.net/index.php/category/php/
[Howto]: https://www.igorkromin.net/index.php/category/howto/