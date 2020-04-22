### constructor
```php
$blade=new bladeone\BladeOne($views,$compile,$mode);
```
- `BladeOne(templatefolder,compiledfolder,$mode)` Creates the instance of BladeOne.
-   **$views** indicates the folder or folders (it could be an array of folders) (without ending backslash) of where the template files (*.blade.php) are located.
-   **$compile** indicates the folder where the result of files will be saved. This folder should have write permission. Also, this folder could be located outside of the Web Root.
-   **$mode** (optional).  It sets the mode of the compile. See [setMode(mode)](#setmode) .  By default it's automatic

Example:  

```php
$blade=new bladeone\BladeOne(__DIR__.'/views',__DIR__.'/compiles');
// or multiple views:
$blade=new bladeone\BladeOne([__DIR__.'/views',__DIR__.'/viewsextras'],__DIR__.'/compiles');
```


### run
```php
echo $blade->run("hello",array("variable1"=>"value1"));
```
- run([template],[array])  Runs the template and generates a compiled version (if its required), then it shows the result.
-   **template** is the template to open. The dots are used for to separate folders.  If the template is called "folder.example" then the engine tries to open the file "folder/example.blade.php"
- - If the template has a slash (/), then it uses the full literal path, ignoring the default extension.  
-   **array (optional)**. Indicates the values to use for the template.  For example ['v1'=>10'], indicates the variable $v1 is equals to 10

Examples:

```php
echo $blade->run("path.hello",array("variable1"=>"value1")); // calls the template in /(view folders)/path/hello.blade.php
echo $blade->run("path/hello.blade.php",array("variable1"=>"value1")); // calls the template in /(view folders)/path/hello.blade.php
```

### share

It adds a global variable

```php
echo $blade->share("global","valueglobal"));
echo $blade->run("hello",array("variable1"=>"value1"));
```

### setOptimize(bool=false)

If true then it optimizes the result (it removes tab and extra spaces).  
By default BladeOne will optimize the result.

```php
$blade->setOptimize(false); 
```

### setIsCompiled(bool=false)

If false then the file is not compiled and it is executed directly from the memory.
This behaviour is slow because the compiled file is used as a cache and without 
this file, then the file is compiled each time.     
By default the value is true   
It also sets the mode to MODE_SLOW   

```php
$blade->setIsCompiled(false); 
```

### setMode

It sets the mode of compilation.

> If the constant BLADEONE_MODE is defined, then it has priority over setMode()

|mode|behaviour|
|---|---|
|BladeOne::MODE_AUTO|Automatic, BladeOne checks the compiled version, if it is obsolete, then a new version is compiled and it replaces the old one|
|BladeOne::MODE_SLOW|Slow, BladeOne always compile and replace with a new version.  It is useful for development|
|BladeOne::MODE_FAST|Fast, Bladeone never compile or replace the compiled version, even if it doesn't exist|
|BladeOne::MODE_DEBUG| It's similar to MODE_SLOW but also generates a compiled file with the same name than the template.


### setFileExtension($ext), getFileExtension

It sets or gets the extension of the template file. By default, it's .blade.php

> The extension includes the leading dot.

### setCompiledExtension($ext), getCompiledExtension

It sets or gets the extension of the template file. By default, it's .bladec

> The extension includes the leading dot.




### runString
```php
echo $blade->runString('<p>{{$direccion}}</p>', array('direccion'=>'cra 20 #33-58'));
```
- runString([expression],[array])  Evaluates the expression and returns the result.
-   expression = is the expression to evaluate
-   array (optional). Indicates the values to use for the template.  For example ['v1'=>10'], indicates the variable $v1 is equals to 10

### directive
It sets a new directive (command) that runs on compile time.
```php
$blade->directive('datetime', function ($expression) {
    return "<?php echo ($expression)->format('m/d/Y H:i'); ?>";
});
```
```html
@datetime($now)
```

### directiveRT
It sets a new directive (command) that runs on runtime time.
```php
$blade->directiveRT('datetimert', function ($expression) {
    echo $expression->format('m/d/Y H:i');
});
```

```html
@datetimert($now)
```


### BLADEONE_MODE (global constant) (optional)

It defines the mode of compilation (via global constant) See [setMode(mode)](#setmode) for more information.

```php
define("BLADEONE_MODE",BladeOne::MODE_AUTO);
```

- `BLADEONE_MODE` Is a global constant that defines the behaviour of the engine.
- Optionally, you could use `$blade->setMode(BladeOne::MODE_AUTO);`

### setErrorFunction
In order to use `@error()`, you must first add a callback function so that BladeOne knows where to get your errors from.

The callback will be passed the `$key` to find errors for, and must return `false` if no error is found, and `true` if it is.

If you want to use `$message` as per the Laravel implementation, just before sure your error callback returns an error `string` or `false` if not found:
```php
$errorCallback = function($key = null) use ($errorArray) {
    if (array_key_exists($key, $errorArray)) {
        return $errorArray[$key];
    }

    return false;
};

$blade->setErrorFunction($errorCallback);
```

```php
<input id="title" type="text" class="@error('title') is-invalid @enderror">

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

### setCanFunction and setAnyFunction
The `setCanFunction`  must be set in order to use `@can`/`@cannot`/`@elsecan`/`@Eesecannot`, and likewise `setAnyFunction` is used to allow `@canany` to work.

Very similar to `setErrorFunction`, just pass a `callable` in which will return a `bool` value indicating is the current user can perform a given action:

```php
$blade->setCanFunction(function($action, $subject = null) {
    // Perform your permissions checks here
    
    return true;
});
```

#### Quick permission validation
You can also provide the current user's permissions via the `setAuth` method for a quick solution:

```php
$permissions = ['read', 'write'];
$blade->setAuth($username, $role, $permissions);
```

This method will perform a simple check to see if the action requested by `@can`/`@cannot` etc is in the provided array of permissions.

Although this works fine for simple solutions, adding a full-featured check via `setCanFunction` and `setAnyFunction` is advisable.


### setBaseUrl($url)
It sets the base url.

```php
$obj=new BladeOne();
$obj->setBaseUrl("https://www.example.com/urlbase/"); // with or without trail slash
```



### getBaseUrl()
It gets the current base url.

```php
$obj=new BladeOne();
$url=$obj->getBaseUrl(); 
```

### addAssetDict($name,$url)
It adds an alias to an asset. It is used for `@asset` and `@relative`. If the name exists then `$url` is used.

```php
$obj=new BladeOne();
$url=$obj->addAssetDict('css/style.css','http://....'); 
```

## Util methods

It is a collection of methods not used directly by the end user but used in some functionalities.

### stripQuotes

Return true if the string is a php variable (it starts with $)

### addInsideQuote

Execute the user defined extensions.

### isQuoted

Returns true if the text is surrounded by quotes (double or single quote)

### isVariablePHP

Return true if the string is a php variable (it starts with $)

### stripParentheses

Strip the parentheses from the given expression.

### startsWith

Determine if a given string starts with a given substring.
