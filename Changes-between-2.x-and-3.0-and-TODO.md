## Changes between 2.x and 3.0

- @defaultcase now is called @default  (BladeOneLogic)
- @break is now required for @switch/@case
- BladeOneLogic is now merged with BladeOne.  BladeOneLogic is discontinued.
- New tags of security (optional).
- New tags for injection

## todo

- @section / @show versus @endsection

- hello@@world fails to render hello@world.  However, hello @@world render hello@world.  

- extends bug. If you use extends then, every content after the last @endsetion will be rendered at the top of the page.  
  Solution: avoid to add any content after the last @endsection, including spaces and empty lines.

- Some functionalities are not available for PHP lower than 7.0.

bad example:
```html
@extends("_shared.htmltemplate")
@section("content")
@endsection
this is a bug
```

result:
```html
this is a bug
<!DOCTYPE html>
<html>
   <head>....</head>
   <body>....</body>
</html>
```

bad too: (check the empty line at the bottom).  This is not as bad but a small annoyance.
```html
@endsection(line carriage)
(empty line)
```

good:
```html
@endsection
```