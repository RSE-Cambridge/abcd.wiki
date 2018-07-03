# Using ABCD from the command line interface

ABCD can be used both for one-off commands
```
$ abcd select [query]
[output]
```
or as its own command interpreter
```
$ abcd
connected to $DB
(abcd) select [query]
[output]
```
these two modes are broadly equivalent and support the same commands. There are some minor differences - most notably the shell will try to interpret some special characters like `>` and `<`. To use these in queries entered into the shell they can either be quoted
```
$ abcd count total_energy \> -100
[output]
```
or replaced with synonyms `gt` and `lt`
```
$ abcd count total_energy gt -100
[output]
```

In the abcd command interpreter however, these characters are not treated specially so do not need to be quoted
```
$ abcd
connected to $DB
(abcd) count total_energy > -100
[output]
```

## Commands

To import and export data from `.xyx` files into the data base.
- [`import`](#importing-data)
- [`export`](#exporting-data)

To explore the frames stored in the database.
- `select`
- `count`
- `keys`
- `hist`

### Importing Data

```
$ abcd import data1.xyz data2.xyz

```

### Exporting data

```
$ abcd export <query>
```

### Counting matching frames

```
$ abcd count <query>
```

### Exploring properties of frames

```
$ abcd keys
```

## Queries

```
command := (select <columns> | count | hist <column> | <keys>) [where <query>]
columns := <column> [<columns>]
query := <expr> [(and | or) <query>]
expr := <id> <op> ( value | <id> )
op := gt | lt | geq | leq | eq
```

