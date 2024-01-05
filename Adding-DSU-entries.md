You'll want to `add` some DSU activities (entries) for a particular day:

`dsu add [OPTIONS] DESCRIPTION`

`dsu a [OPTIONS] DESCRIPTION`

Adding DSU entry using this command will _add_ the DSU entry for the given day or date, and then _display_ the DSU entries for that day or date. If no OPTION is provided, the DSU entry will be be added to the current date.

**NOTE:** You cannot add duplicate entries for the same day; that is, entry DESCRIPTIONS need to be unique within an entry group for the given day.

# Today
If you need to add a DSU entry for the current day (today), you can use the `-n`|`--today` option. Today (`-n`) is the default; therefore, the `-n` flag is optional if you want to add a DSU entry for the _current day_ (today). For example, the below commands will both accomplish the same thing:

`dsu add [-n|--today] "Pair with John on ticket IN-12345"`

`dsu a "Pair with John on ticket IN-12345"`

# Yesterday
If for some reason you need to add a DSU entry for yesterday, you can use the `-y`| `--yesterday` option. Both of the below commands accomplish the same thing:

`dsu add --yesterday "Pick up ticket IN-12345"`

`dsu a -y "Pick up ticket IN-12345"`

# Tomorrow
If you need to add a DSU entry for tomorrow, you can use the `-t`|`--tomorrow` option:

`dsu add --tomorrow "Pick up ticket IN-12345"`

`dsu a -t "Pick up ticket IN-12345"`

# Miscellaneous Date

Both of the below examples will accomplish the same thing, assuming the current year is 2023; the current year is assumed when omitted:

**NOTE:** When **omitting year**, dates must be entered in `MM/DD` format.
**NOTE:** When **including year**, dates must be entered in `YYYY/MM/DD` format.

`dsu add --date 2023/12/31 "Attend New Years Coffee Meet & Greet"`

`dsu a -d 12/31 "Attend New Years Coffee Meet & Greet"`

See the [Dates, MNEMONICS and relative date MNEMONICS](Dates,-MNEMONICS-and-relative-date-MNEMONICS) page for more information on acceptable DATE formats used by `dsu`, MNEMONICS and relative date MNEMONICS.
