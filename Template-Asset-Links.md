## Asset Links

The next libraries are designed to work with assets (CSS, JavaScript, images, and so on). While it's possible to show an asset without a special library but it's a challenge if you want to work with a relative path using an MVC route.

For example, let's say the next example:
http://localhost/img/resource.jpg

you could use the full path.
```html
<img src='http://localhost/img/resource.jpg' />
```
However, it will fail if the server changes.
So, you could use a relative path.
```html
<img src='img/resource.jpg' />
```
However, it fails if you are calling the web
http://localhost/controller/action/

because the browser will try to find the image at
http://localhost/controller/action/img/resource.jpg
instead of
http://localhost/img/resource.jpg

So, the solution is to set a base URL and to use an absolute or relative path

Absolute using `@asset`
```html
<img src='@asset("img/resource.jpg")' />
```
is converted to
```html
<img src='http://localhost/img/resource.jpg' />
```

Relative using @relative
```html
<img src='@relative("img/resource.jpg")' />
```
is converted to (it depends on the current url)
```html
<img src='../../img/resource.jpg' />
```

It is even possible to add an alias to resources. It is useful for switching from local to CDN.

```php
$blade->addAssetDict('js/jquery.min.js','https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js');
```
so then
```html
@asset('js/jquery.min.js')
```

returns
```html
https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js
```

:file_folder: Example: [BladeOne/examples/relative1/relative2/callrelative.php](https://github.com/EFTEC/BladeOne/blob/master/examples/examplerelative.php)


### @asset
It returns an absolute path of the resource. 

```html
@asset('js/jquery.js')
```
Note: it requires to set the base address as 
```php
$obj=new BladeOne();
$obj->setBaseUrl("https://www.example.com/urlbase/"); // with or without trail slash
```
> Security: Don't use the variables $SERVER['HTTP_HOST'] or $SERVER['SERVER_NAME'] unless the url is protected or the address is sanitized.


### @resource

It's similar to `@asset`. However, it uses a relative path.
```
@resource('js/jquery.js')
```


Note: it requires to set the base address as 
```php
$obj=new BladeOne();
$obj->setBaseUrl("https://www.example.com/urlbase/"); // with or without trail slash
```
