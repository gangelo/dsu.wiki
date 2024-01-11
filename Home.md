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


## Displaying command help

Typing `dsu help <COMMAND>` where COMMAND is the name of any `dsu` command, will display the help for that command.

### Examples

```
dsu help add
```
```
dsu h a # Equivalent to the above, only using shorthand
```

<img width="1166" alt="image" src="https://github.com/gangelo/dsu/assets/346917/3337a558-48f1-4b42-b7c5-ffd20f899c72">

## Displaying subcommand help
You can display help for any command _subcommand_.

Some `dsu` commands have subsequent _subcommands_. `dsu` commands that display the **SUBCOMMAND** banner, have subsequent _subcommands_.

<img width="725" alt="image" src="https://github.com/gangelo/dsu/assets/346917/2b38bf6e-960e-40a9-b226-5bf7af12814c">

Typing `dsu <COMMAND> help <SUBCOMMAND>` where SUBCOMMAND is the name of any subcommand corresponding to _COMMAND_, will display the help for that subcommand.

### Examples

Here we see that the `dsu edit` command has _subcommands_.

```
dsu help
```
<img width="721" alt="image" src="https://github.com/gangelo/dsu/assets/346917/7708073e-dfc4-4f29-9b9e-2fbdae10c899">

Here we see the _names_ of these subcommands (`date`, `today`, `tomorrow` and `yesterday`)
```
dsu help edit
```
<img width="545" alt="image" src="https://github.com/gangelo/dsu/assets/346917/40e25fb8-4760-486d-98dd-18a96f4aba57">

You can display help for any of these _subcommands_.
```
dsu edit help date
```

<img width="1219" alt="image" src="https://github.com/gangelo/dsu/assets/346917/583759fe-b348-4740-a9f0-0755fddceee5">

```
dsu edit help today
```
<img width="315" alt="image" src="https://github.com/gangelo/dsu/assets/346917/740fdc11-9422-4042-8bf0-70fb0d5ea212">

```
dsu edit help tomorrow
```
<img width="314" alt="image" src="https://github.com/gangelo/dsu/assets/346917/d58ec3cc-bc3f-47ad-8b92-6ecdd6387785">

```
dsu edit help yesterday
```
<img width="314" alt="image" src="https://github.com/gangelo/dsu/assets/346917/e06d7f4f-83fd-45a9-8ea1-a7d60ce63cdc">
