# Option Aliasing

It may be convenient or necessary to alias some options to other names.

Aliasing options may also provide a stepping stone to deprecating old option names.

This section will explain methods for aliasing short-options (single-character) and long-options.

## Aliasing short options

Typically, short options can be fully specified as:
```ruby
opt :myopt, "my option", :short => :m
```
or
```ruby
opt :myopt, "my option", :short => "-m"
```

To provide multiple short-option aliases for the same option, use an Array of strings or symbols instead:

```ruby
opt :size, "size/length", :short => ['s', 'l']
```


## Aliasing long options

By default, the option name is the same as the first-argument to `opt`.

This opt is accessed internally with `[:big]`, and is given on the command-line with `--big`.
```ruby
opt :big, "is it big?"
```

### long

Renaming an option can be done with `:long` so that the internal and external names are decoupled.

This opt is accessed internally with `[:big]`, but is given on the command-line with `--huge`.

```ruby
opt :big, "is it big?", :long => 'huge'
```

### alt

Alternate external long-option names can be provided using `:alt`

This opt is accessed internally as `:concat`, but can be given on the command-line as either `--concat`, `--cat` or `--append`

```ruby
opt :concat, 'concatenate flag', alt: ['cat', '--append']
```

### alt + long

Both long and alt can be used so that the option name is not available externally.

This opt is accessed internally as `:array_len`, but can be given on the command-line as either `--size` or `--length`.

```ruby
opt :array_len, 'set Array length', long: 'size', alt: 'length', type: Integer
```
