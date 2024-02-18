With the advent of `dsu` **v3.0.0**, _Projects_ have been introduced.

A `dsu` _Project_ is a way of grouping DSU entries together. All DSU entries belong to a _Project_. Consequently, _projects_ allow you manage DSU entries for different teams. For example, if you belonged to multiple agile development teams, you would want to keep your DSU entries for these teams separate.

# The _default_ project

When you install `dsu` **3.0.0**, any entries you may have had prior, are added to the `dsu` _default_ project. The `dsu` default project can be renamed to something more meaningful (see `dsu project help rename`).


# Creating a project
You can create `dsu` "projects" to manage DSU entries. Typically you would want to use `dsu` projects to segregate your DSU entries to be shared with different agile teams.

```
dsu project create PROJECT_NAME [PROJECT_DESCRIPTION]
```
```
dsu p c PROJECT_NAME [PROJECT_DESCRIPTION] # Equivalent to the above, only using shortcuts
```

## Examples
```
dsu project create "GSA" "General Services Administration"
```
```
dsu p c "GSA" "General Services Administration" # Equivalent to the above, only using shortcuts
```

_PROJECT_DESCRIPTION_ is optional. If omitted, a project description of "_<PROJECT_NAME>_ project" is used, where _PROJECT_NAME_ is the name of the project entered.
```
dsu project create "DHS Global"
```
```
dsu p c "DHS Global"
```
<img width="740" alt="image" src="https://github.com/gangelo/dsu/assets/346917/928450ea-792b-4118-b975-6d08174f506f">


# Deleting a project
You can delete `dsu` "projects" if you don't need them anymore. Deleting a `dsu` project permanently removes the project and all DSU _entries_ associated with the project. Projects can be deleted using the _PROJECT_NAME_ or _PROJECT_NUMBER_. If _PROJECT_NAME_ is used, the project will be deleted. If _PROJECT_NUMBER_ is used, the project equating to the nth project in the list of projects will be deleted (see [Listing projects](#listing-projects)).

```
dsu project delete [PROJECT_NAME|PROJECT_NUMBER]
```
```
dsu p d [PROJECT_NAME|PROJECT_NUMBER] # Equivalent to the above, only using shortcuts
```

## Examples
```
dsu project create "GSA" "General Services Administration"
```


# Listing projects

# Renaming a project

# Using a project