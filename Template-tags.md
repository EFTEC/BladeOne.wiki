## Template tags

## Basic
| Tag               | Note                                                         | Example            |
| ----------------- | ------------------------------------------------------------ | ------------------ |
| {{$variable}}     | It shows a variable or evaluates a function. The result is escaped (i.e. encoding special characters) | {{$country}}       |
| {!!$variable!!}   | It shows a variable or evaluates a function. The result is not escaped. | {!!$country!!}     |
| {{-- text --}}    | It is a comment (the content inside is not evaluated)        | {{-- hi there --}} |
| @tag / @tag($arg) | It calls a tag or method defined by the library              | @dump($variable)   |
|@{{$variable1}}|show the value of the content directly (not evaluated, useful for js)|@{{$country}}|
|{{ $name or 'Default' }}|value or default|{{$country or "no country"}}|
|{{Class::StaticFunction($variable)}}|call and show a function (the function should return a value)|{{var_dump($variable)}}<br />{{Class::method($variable)}}|
