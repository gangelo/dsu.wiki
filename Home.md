# Welcome to the `dsu` wiki.

# Install
```shell
gem install dsu
```

# Displaying help

After installation (`gem install dsu`), the first thing you may want to do is run the `dsu` help.

`$ dsu` or `$ dsu help`
```shell
#=>
Commands:
  dsu add|a [OPTIONS] DESCRIPTION  # Adds a DSU entry...
  dsu browse|b SUBCOMMAND          # Browse DSU entries...
  dsu config|c SUBCOMMAND          # Manage configuration...
  dsu delete|d SUBCOMMAND          # Delete DSU entries...
  dsu edit|e SUBCOMMAND            # Edit DSU entries...
  dsu export|x SUBCOMMAND          # Export DSU entries...
  dsu help [COMMAND]               # Describe available...
  dsu import|m SUBCOMMAND          # Imports DSU entries...
  dsu info|i                       # Displays information...
  dsu list|l SUBCOMMAND            # Displays DSU entries...
  dsu theme|t SUBCOMMAND           # Manage DSU themes...
  dsu version|-v|v                 # Displays this gem version

Options:
  [--debug], [--no-debug]
```

Typing `dsu <COMMAND>` where COMMAND is the name of any `dsu` command, will display the help for that command. For example:

```
dsu edit
```


Typing `dsu <COMMAND> <SUBCOMMAND>` where SUBCOMMAND is the name of any COMMAND SUBCOMMAND, will display the help for that command's subcommand. For example:

```
dsu edit help date
```
