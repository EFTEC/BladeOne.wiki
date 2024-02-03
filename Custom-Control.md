There are several ways to create a new control.
BladeOne does not support Laravel x-controls but it has other ways to do the same operation.

## Creating a compile control.
A compiled code is a method that creates a PHP file. It gives the best performance because it generates a PHP code but it lacks flexibility.

### Extending the class:
It is possible to add a new compile tag creating a new method inside the class. This method must start with the name "compile", and optionally could contain an expression.
This code returns a PHP code, so this method is only executed at compile time.
In the code
```php
class MyClass extends  BladeOne {
   public function compileNewtag($expression) { // @newtag(...)
        return $this->blade->wrapPHP("operation$expression",false,false); // it will return the next code <?PHP echo operation(....); ?>
   }
}
```
In the template:
```HTML
  @newtag("hello","world")
```

### Adding a method without extending the class.
If you don't want to extend the class, then you can add a new method using the next way:
```php
$blade->methods['compileNewtag']=function($args) {
      return $this->blade->wrapPHP("operation$expression",false,false); 
};
```
## Creating a runtime control
Sometimes you want something more advanced. In this case, you can create a control at runtime. 
> This method is called every time it is visualized, instead, the compile method is called only when the control is compiled (usually once).
> This method must start with the name "runtime", and the second letter must be in uppercase.

In the code:
```php
$blade->methods['runtimeNewtag']=function(array $args) { // @newtag(a1="20" a2="30")
   return "method one ".$args['a1'].','.$args['a2'];
};
// or
class MyClass extends  BladeOne {
   public function runtimeNewtag(array $args) { 
        return "method one ".$args['a1'].','.$args['a2'];
   }
}
```
In the template:
```HTML
  @newtag(a1="20" a2="30")
```
> Note: The template code for runtime control is written differently. The runtime version allows named arguments and they mustn't be separated by a comma.
> runtime: @newtag(a1="20" a2="30")
> compile: @newtag("20","30")

