# `dsu`

`dsu` is a [ruby gem](https://rubygems.org/gems/dsu) that enables anyone practicing [Agile methodology](https://www.agilealliance.org/agile101/) to record, keep track of and manage their [daily standup (DSU)](https://www.agilealliance.org/glossary/daily-meeting/) activities.

- `dsu` uses _no_ network connections whatsoever.
- `dsu` stores all of its data _locally_, in .json files.
- `dsu` is a simple (but powerful) command-line tool for users who _love_ to work within the terminal.
- `dsu` versioning follows the [semantic versioning standard](https://semver.org/) (MAJOR.MINOR.PATCH).
  - See the [CHANGELOG.md](https://github.com/gangelo/dsu/blob/main/CHANGELOG.md) before upgrading to a MAJOR `dsu` version.
  - See the [Exporting DSU entries](https://github.com/gangelo/dsu/wiki/Exporting-DSU-entries) wiki on how to export (backup) your data.

# Installation
```
gem install dsu
```

# Displaying help

After installation (`gem install dsu`), the first thing you may want to do is run the `dsu` help.

From your terminal...
```
dsu help
```

```
dsu # Equivalent to the above
```

<img width="833" alt="image" src="https://github.com/gangelo/dsu/assets/346917/27cafdf8-18bb-486d-a994-4742fa8886eb">


# Displaying command help

Typing `dsu help <COMMAND>` where COMMAND is the name of any `dsu` command, will display the help for that command. For example:

```
dsu help add
```
```
dsu h a # Equivalent to the above, only using shorthand
```

<img width="1166" alt="image" src="https://github.com/gangelo/dsu/assets/346917/3337a558-48f1-4b42-b7c5-ffd20f899c72">

# Displaying subcommand help

Typing `dsu <COMMAND> help <SUBCOMMAND>` where SUBCOMMAND is the name of any COMMAND SUBCOMMAND, will display the help for that command's subcommand. For example:

```
dsu edit help date
```

<img width="1219" alt="image" src="https://github.com/gangelo/dsu/assets/346917/583759fe-b348-4740-a9f0-0755fddceee5">

