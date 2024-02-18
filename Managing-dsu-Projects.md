With the advent of `dsu` **v3.0.0**, _Projects_ have been introduced.

A `dsu` _Project_ is a way of grouping DSU entries together. All DSU entries belong to a _Project_. Consequently, _projects_ allow you manage DSU entries for different teams. For example, if you belonged to multiple agile development teams, you would want to keep your DSU entries for these teams separate.

# The _default_ project

When you install `dsu` **3.0.0**, any entries you may have had prior, are added to the `dsu` _default_ project. The default `dsu` project (named _"default"_), can be renamed to something more meaningful (see [Renaming a project](#renaming-a-project)).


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


# Using a project
DSU _entries_ are added to the _"current"_ `dsu` project. In order to designate a particular project to be the "current" project, you must first issue the `dsu project use` command against that project. You can set the current project by _PROJECT_NAME_ or _PROJECT_NUMBER_. If _PROJECT_NAME_ is used, the project having that name will become the current project. If _PROJECT_NUMBER_ is used, the project equating to the nth project in the list of projects will become the current project (see [Listing projects](#listing-projects)). You can also designate a project to be the "default" project by using the `--default` option.
```
dsu project use [OPTIONS] [PROJECT_NAME|PROJECT_NUMBER]
```
```
dsu p u [OPTIONS] [PROJECT_NAME|PROJECT_NUMBER] # Equivalent to the above, only using shortcuts
```

## Examples
```
dsu project use "DHS Global"
```
```
dsu p u "DHS Global" # Equivalent to the above, only using shortcuts
```

The below commands will accomplish the same as the above commands, only using _PROJECT_NUMBER_.
```
dsu project use 2
```
```
dsu p u 2 # Equivalent to the above, only using shortcuts
```

### Before
<img width="743" alt="Screen Shot 2024-02-17 at 8 34 38 PM" src="https://github.com/gangelo/dsu/assets/346917/b704fd8b-61bf-4b7d-958f-d8ae6193df40">

### After
<img width="740" alt="Screen Shot 2024-02-17 at 8 42 24 PM" src="https://github.com/gangelo/dsu/assets/346917/4f0bb686-168e-422d-a818-e75d7f78ec6b">


## Designating the default project
You can also designate a project to be the "default" project by using the `--default` option. The advantage of designating a project to be the "default" project, is that certain `dsu` commands can be issued without designating a _PROJECT_NAME_ or _PROJECT_NUMBER_, in which case, the _default_ project will be used. For example, [`dsu project delete`](#deleting-a-project), [`dsu project rename`](#renaming-a-project) and [`dsu project use`](#using-a-project).

## Examples
```
dsu project use --default "DHS Global"
```
```
dsu p u -d "DHS Global" # Equivalent to the above, only using shortcuts
```

### Before
<img width="743" alt="Screen Shot 2024-02-17 at 8 34 38 PM" src="https://github.com/gangelo/dsu/assets/346917/69f6e88b-d86b-4216-b0c7-31b1cc395ae5">

### After
<img width="741" alt="Screen Shot 2024-02-17 at 8 30 47 PM" src="https://github.com/gangelo/dsu/assets/346917/51c1d885-27a6-4e7d-aea5-4d28a9f6da38">


# Deleting a project
You can delete `dsu` "projects" if you don't need them anymore. Deleting a `dsu` project _permanently removes the project and all DSU entries associated with the project_, so be sure you want to do this. Projects can be deleted using the _PROJECT_NAME_ or _PROJECT_NUMBER_. If _PROJECT_NAME_ is used, the project will be deleted. If _PROJECT_NUMBER_ is used, the project equating to the nth project in the list of projects will be deleted (see [Listing projects](#listing-projects)).

```
dsu project delete [PROJECT_NAME|PROJECT_NUMBER]
```
```
dsu p d [PROJECT_NAME|PROJECT_NUMBER] # Equivalent to the above, only using shortcuts
```

## Examples
```
dsu project delete "GSA"
```
```
dsu p d "GSA" # Equivalent to the above, only using shortcuts
```

The below command deletes the project equating to the 2nd project in the projects list (see [Listing projects](#listing-projects)). Consequently, the **"DHS Global"** project would be deleted.
```
dsu project delete 2
```
```
dsu p d 2 # Equivalent to the above, only using shortcuts
```
<img width="754" alt="Screen Shot 2024-02-17 at 7 09 07 PM" src="https://github.com/gangelo/dsu/assets/346917/e02100af-fa39-4aa7-84cf-53b3801653da">


# Listing projects
You can display a list of `dsu` projects at any time using the `dsu project list` command. This command will also highlight the _default_ and _current_ projects.

## Examples
```
dsu project list
```
```
dsu p l # Equivalent to the above, only using shortcuts
```
<img width="747" alt="Screen Shot 2024-02-17 at 7 29 40 PM" src="https://github.com/gangelo/dsu/assets/346917/57ef86c5-67ce-4991-93d1-66d02a13f08a">


# Renaming a project
You can rename a project at any time using the `dsu project rename` command. Projects can be renamed by _PROJECT_NAME_ or _PROJECT_NUMBER_. If _PROJECT_NUMBER_ is used, the project equating to the nth project in the list of projects will be renamed (see [Listing projects](#listing-projects))
```
dsu project rename PROJECT_NAME|PROJECT_NUMBER NEW_PROJECT_NAME [NEW_PROJECT_DESCRIPTION]
```
```
dsu p r PROJECT_NAME|PROJECT_NUMBER NEW_PROJECT_NAME [NEW_PROJECT_DESCRIPTION] # Equivalent to the above, only using shortcuts
```

## Examples
```
dsu project rename "DHS Global" "New Name" "New Description"
```
```
dsu p r "DHS Global" "New Name" "New Description" # Equivalent to the above, only using shortcuts
```

The following command will accomplish the same as the above, only using _PROJECT_NUMBER_.
```
dsu project rename 2 "New Name" "New Description"
```
```
dsu p r 2 "New Name" "New Description" # Equivalent to the above, only using shortcuts
```
### Before
<img width="754" alt="Screen Shot 2024-02-17 at 7 09 07 PM" src="https://github.com/gangelo/dsu/assets/346917/12827105-ae12-4792-817e-55dd38b1fcba">

### After
<img width="747" alt="Screen Shot 2024-02-17 at 7 49 59 PM" src="https://github.com/gangelo/dsu/assets/346917/e1521a6f-e3cd-49c3-ac54-183dce0590cc">

**NOTE:** The `dsu project list` command sorts projects _ascending_ by project name; consequently, _New Name_ project is now #3 on the projects list.
