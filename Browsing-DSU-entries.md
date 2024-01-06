You can browse DSU entries for the current week, month and year. `dsu browse` is _somewhat_ similar to `dsu list` with added `week`, `month` and `year` convenience SUBCOMMANDs. `dsu browse` is also different from `dsu list` in that it _pipes_ its output to the terminal, so you can conveniently scroll through the your entries using your <kbd>keyboard</kbd> or mouse.

<kbd>Keyboard</kbd> and/or mouse behavior while browsing (scrolling), is operating system dependent; `dsu browse` pipes its output to the terminal using `less` on nix systems, and `more` on Windows systems.

## Browsing the current week
Browses the DSU entries for the _current week_, of the current year.

```
dsu browse week # Browse the current week, for the current year
```

```
dsu b w # Equivalent to the above, only using shortcuts
``` 

## Browsing the current month
Browses the DSU entries for the _current month_, of the current year.

```
dsu browse month # Browse the current month, for the current year
```

```
dsu b m # Equivalent to the above, only using shortcuts
```

## Browsing the current year
Browses the DSU entries for the _current year_.

```
dsu browse year # Browse the current year
```

```
dsu b y # Equivalent to the above, only using shortcuts
```
