## variables
|Tag|Note|
|---|---|
|{{$variable1}}|show the value of the variable using htmlentities (avoid xss attacks)|
|@{{$variable1}}|show the value of the content directly (not evaluated, useful for js)|
|{!!$variable1!!}|show the value of the variable without htmlentities (no escaped)|
|{{ $name or 'Default' }}|value or default|
|{{Class::StaticFunction($variable)}}|call and show a function (the function should return a value)|


### @compilestamp($format='')
It shows the current date of the compiled template

```html
@compileStamp() // returns the current date and time as "Y-m-d H:i:s"
@compileStamp('d') // returns the current date AND TIME AS "d" (day)
```

### @viewname($type='') 

It shows the name of the template

```html
@viewname('compiled') // the full filename of the compiled file
@viewname('template') // the full filename of the template
@viewname('') // the name of the filename
```


## @set
```
@set($variable=[value])
```
`@set($variable)` is equals to `@set($variable=$variable+1)`
- `$variable` defines the variable to add. If not value is defined and it adds +1 to a variable.
- value (option) define the value to use.