For larger tool-sets it may be preferable to use commands in a manner similar to `git`, `thor`, etc.:

e.g: `git --global-option <b>command</b> --command-option1 --command-option2`

For this purpose, Optimst-XL has added a DSL to support subcommands.

If `subcmd`s are used, then OptimistXL::options will return an object instead of  a `Hash`.
This objects contains fields for `global_options`, `subcommand` and `subcommand_options`.

## Example script:

```
require 'optimist_xl'
result = OptimistXL::options do
  version 'gitstyle.rb v0.0.1'
  banner "Usage:"
  banner "  gitstyle.rb [options] [<command> [suboptions]]\n \n"
  banner "Options:"
  opt :no_pager, "Disable paging"
  subcmd(:clone) do
    banner 'Clone a repository into a new directory'
    opt :depth, "depth", :type => :integer
    opt :bare, "bare mode"
    opt :mirror, "mirror something"
  end
  subcmd(:init) do
    banner 'Create an empty Git repository or reinitialize an existing one'
    opt :quiet, "be quiet"
  end
end
pp result
```

## Sample non-help output:
```
$ ./gitstyle2.rb 
Error: no subcommand provided.
Try --help for help.

$ ./gitstyle2.rb clone --depth 5
#<OptimistXL::SubcommandResult:0x00000000026e3c30
 @global_options={:no_pager=>false, :version=>false, :help=>false},
 @leftovers=[],
 @subcommand="clone",
 @subcommand_options=
  {:depth=>5, :bare=>false, :mirror=>false, :help=>false, :depth_given=>true}>

$ ./gitstyle2.rb init
#<OptimistXL::SubcommandResult:0x00000000011ed9e8
 @global_options={:no_pager=>false, :version=>false, :help=>false},
 @leftovers=[],
 @subcommand="init",
 @subcommand_options={:quiet=>false, :help=>false}>

```
## Sample help output:

Top-level help message for the tool

```
$ ./gitstyle2.rb -h
Usage:
  gitstyle.rb [options] [<command> [suboptions]]
 
Options:
  -n, --no-pager    Disable paging
  -v, --version     Print version and exit
  -h, --help        Show this message
```
Help message for a command

```
$ ./gitstyle2.rb init -h
Create an empty Git repository or reinitialize an existing one
  -q, --quiet    be quiet
  -h, --help     Show this message
```
