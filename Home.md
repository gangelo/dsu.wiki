
# What is `dsu`?

`dsu` is a [ruby gem](https://rubygems.org/gems/dsu) that enables anyone practicing [Agile methodology](https://www.agilealliance.org/agile101/) to record, keep track of and manage their [daily standup (DSU)](https://www.agilealliance.org/glossary/daily-meeting/) activities.

- `dsu` is a simple (but powerful) command-line tool for users who _love_ to work within the terminal.
- `dsu` stores all of its data _locally_, in .json files.
- `dsu` uses _no_ network connections whatsoever.

# Install
```shell
gem install dsu
```

# Displaying help

After installation (`gem install dsu`), the first thing you may want to do is run the `dsu` help.

`$ dsu` or `$ dsu help`

<img width="831" alt="image" src="https://github.com/gangelo/dsu/assets/346917/2fd9d625-0591-4e53-b27b-55e9ba97eb71">

# Display command help

Typing `dsu help <COMMAND>` where COMMAND is the name of any `dsu` command, will display the help for that command. For example:

```
dsu help edit
```

<img width="545" alt="image" src="https://github.com/gangelo/dsu/assets/346917/ad1e9c6a-560f-4c50-8dff-7b747d6f9dc5">

# Displaying subcommand help

Typing `dsu <COMMAND> help <SUBCOMMAND>` where SUBCOMMAND is the name of any COMMAND SUBCOMMAND, will display the help for that command's subcommand. For example:

```
dsu edit help date
```

<img width="1213" alt="image" src="https://github.com/gangelo/dsu/assets/346917/5f5da133-2c13-46d6-a737-70e63aed19d8">
