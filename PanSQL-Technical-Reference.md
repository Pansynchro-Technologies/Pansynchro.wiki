# Basic concepts

PanSQL is Pansynchro's frontend scripting language for building data pipelines.  For a simple introduction to how it works, have a look at the [Building A Simple Data Pipeline](https://pansynchro.tech/building-a-simple-data-pipeline-part-1-your-first-sync/) tutorial series; for an in-depth look at the script commands, look here.

## Statements

A PanSQL script is made up of a series of *statements,* or commands.  With a few exceptions, every statement is a single line in length, ending in a newline.  When run, the script will execute generally top-to-bottom, though not necessarily strictly so in cases where order is not relevant.

## Variables

Variables represent individual components of the data pipeline.  They are declared by some statements and used by other statements.  Every variable has a well-defined type, established by the statement that declared it.  Attempting to redeclare a variable whose name already exists in the script, to use a variable of the wrong type, or to use an undeclared variable, will result in the script compiler raising an error and aborting compilation.

## Comments

Comments in PanSQL follow the SQL model: a `--` (double-hyphen) will begin a single-line comment that lasts until the next newline, while multiline comments can be written `/* enclosed in slash-star pairs like so. */`

## Strings

String literals also follow the SQL model: a string should be `'enclosed in single-quotes'`.  A single-quote character inside a string can be escaped by doubling it up: `'This is what SQL''s quote escapes look like.'`

## Json and interpolation

A `Json`-typed variable can be declared directly as a JSON object, like so:

```
declare @myValue as Json = {
   "name" : "value",
   "subObject": {
      "name2" : "value2"
   }
}
```

It can also be customized with script expressions, which get evaluated and interpolated into the JSON value at execution time:

```
declare @nameStuff as Json = {
   "name": @name,
   "nameLength": Len(@name)
}
```

## Variable Initialization

[Script Variables](#Script-Variable) allow the user to customize the execution of a pipeline, by providing values for the variables at execution time.

A script variable declaration can optionally be initialized to a default value.  If it is not, a value for the variable must be provided when the pipeline is run.  (See [Variable Initialization](#Variable-Initialization) above.)  If the value is missing, the pipeline will terminate with an error.  If a default value exists, this value can optionally be replaced by a new value in variable initialization, with one exception: if the default value contains a reference to another script variable, (ie. assigned to the value of another variable, or to an expression that contains a variable within it at any point,) it will not be checked at variable initialization, but computed as the pipeline executes.

Variable initialization is performed by passing a variable initialization file to the pipeline executable as a command-line parameter.  The file is a text file containing a simple JSON object, with the variable names and values as the properties of the object.  (If the variable is declared as type `Json`, the value of the property will be taken exactly as the JSON variable value; no "string escaping" is necessary.)

-----

# Command list

[Abort](#Abort) | [Alter](#Alter) | [Analyze](#Analyze) | [Call](#Call) | [Data Variable](#Data-Variable) | [If](#If) | [Load](#Load) | [Map](#Map) | [Open](#Open) | [Read](#Read) [Save](#Save) | [Script Variable](#Script-Variable) | [Select/With](#select--with) | [Sync](#Sync)

## Abort

Ends execution of a pipeline early.  This is best used inside of the body of an `if` statement, like so:

```
if @something_wrong
(
   Abort
)
```


## Alter

Edits a property on a stream in a data dictionary.  Should be used in conjunction with `analyze`.

**Usage:**
<br>`alter [dictionary].[stream] set [property] = [value]`

**Variables:**
<br>`dictionary` is the variable representing the data dictionary.
<br>`stream` is the name of the stream within the data dictionary.
<br>`property` is the name of the property of the stream.
<br>`value` is the value to set on the property.

**Currently supported properties:**

| Name | Type | Description |
|------|------|-------------|
| `CustomQuery` | string | A custom query used to read data for this stream. Typically used with SQL databases. |


## Analyze

Runs an analyzer on an existing connection, to produce a data dictionary.

**Usage:**
<br>`analyze [analyzer] as [dictionary]`
<br>`analyze [analyzer] as [dictionary] with optimize`
<br>`analyze [analyzer] as [dictionary] with include([names])`
<br>`analyze [analyzer] as [dictionary] with exclude([names])`

**Variables:**
<br>`analyzer` must be a connection previously opened by an [`open` command](#open), of type `analyze`.
<br>`dictionary` declares a data dictionary that will be produced by the command.
<br>`names` is a comma-separated list of one or more names to be included or excluded.  Each name should match a stream name existing in the database or data source being analyzed.

**Options:**

Using a `with` clause allows the `analyze` command to take one or more options.  The `include` and `exclude` options are mutually exclusive; using both on the same command results in an error.  The `optimize` option can be mixed with one of the others, like so: `with optimize, include([names])`.

The analysis process analyzes the database or data source to determine its schema.  The `optimize` option adds a second pass, looking at the data to search for certain patterns that can be optimized by the Pansynchro protocol and annotating the data dictionary with its findings.  It can take a long time to run if the database is large, but it should only have to run once.

The `include` and `exclude` options restrict the analyzer to only considering a subset of streams/tables.  The `exclude` option will analyze every stream not named in its list, while the `include` option will *only* analyze those streams named in the list.

**Note:** The `analyze` command executes at runtime, unlike the `load` command which loads a data dictionary into memory at compile-time.  This means that a data dictionary variable defined by `analyze` will not contain any compile-time information about the contents of the dictionary.  As such, attempting to use it in a command that requires such information, such as [`map`](#Map), [`stream`, or `table`](#Data-Variable), will result in a compile error.  It is recommended to only use `analyze` in conjunction with [`save`](#Save), and potentially [`alter`](#Alter), to produce a new data dictionary file.

## Call

Calls a [SQL function](#Function-Call), without regard for the result value.

**Usage:**
<br>`call [function]([args])`

**Variables:**
<br>`function`: The function to call.
<br>`args`: A comma-separated list of arguments to pass to the function.


## Data Variable

Defines a set of data as either a stream (to be processed in-flight) or a table (stored in memory in its entirety).

**Usage:**
<br>`stream [name] as [dictionary].[streamName]`
<br>`table [name] as [dictionary].[streamName]`

**Variables:**
<br>`name`: Defines the variable with this name.
<br>`dictionary`: A data dictionary previously [loaded](#Load) into the script.
<br>`streamName`: A stream defined in the data dictionary.

**Notes:**

A variable defined as `stream` is intended to be processed only once.  It can be [remapped](#Map) and/or [transformed](#select--with) on the fly.  A `table`, on the other hand, is read into memory and stored, to be used in other transformations.  If a transformation uses a `JOIN` clause, for example, the join target must be a `table`.  Because a `table` reads the entire stream into memory, it should only be used for relatively small data sets; attempting to read a database table with millions of rows into a `table` variable can negatively impact performance.


## If

Allows for pieces of the pipeline script to be executed conditionally.  This is a very simple `if` statement, not designed to support complex if/else chains as seen in full-fledged programming languages, so it has no `else` clause.

**Usage:**<br>
```
if [condition]
(
   [body]
)
```

**Variables:**
<br>`Condition` is an expression that must be of type `bool`.  If it evaluates as true, the body will be executed.
<br>`body` represents the body of the `if` statement.  It can contain any number of PanSQL statements.


## Load

Loads a data dictionary file from the disc.  This happens *at compile-time, not at runtime,* and the contents of the data dictionary are treated as part of the script.

**Usage:**
<br>`load [dictionary] from 'path/to/file'`

**Variables:**
<br>`dictionary` declares a data dictionary that will be produced by the command.
<br>`'path/to/file'` represents a string literal defining the location of the data dictionary file.  If relative paths are used, they will be interpreted relative to the location of the current PanSQL script file.


## Map

When used without `namespace`, remaps the name of a source stream to a differently-named destination stream, and/or maps fields within the stream to different names in the destination.  All mapped names are checked against their respective data dictionaries to ensure that the given names exist and that the declared mappings are compatible with each other.

When used with `namespace`, remaps all streams with one namespace/schema name to another namespace.  This is primarily used for syncing between two different databases or data sources, one of which has namespaces/schemas and the other of which does not.  The keyword `null` signifies the nonexistent namespace.

**Usage:**
<br>`map [inDictionary].[inStreamName] to [outDictionary].[outStreamName]`
<br>`map [inDictionary].[streamName] to [outDictionary].[streamName] with {[old1] = [new1], [old2] = [new2]}`
<br>`map namespace [inSchemaName] to [outSchemaName]`
<br>`map namespace null to [outSchemaName]`
<br>`map namespace [inSchemaName] to null`

**Variables:**
<br>`inDictionary`: the data dictionary representing the source.
<br>`outDictionary`: the data dictionary representing the destination. 
<br>`inStreamName`: the name of a source stream being remapped to a new name.
<br>`outSourceStream`: the name of a destination stream that `inStreamName` is being remapped to.
<br>`streamName`: the name of a stream whose name remains unchanged while individual fields within it are remapped.
<br>`inSchemaName`: the name of a schema/namespace being remapped to a different schema/namespace.
<br>`outSchemaName`: the name of a schema/namespace that another schema/namespace is being remapped to.
<br>`old1`, `old2`: Source field names within a stream that are being remapped.
<br>`new1`, `new2`: Destination field names that the old names are remapped to.

**Notes:**
* This command is not order-sensitive; a `map` statement can be placed anywhere after the relevant data dictionaries have been loaded and before the `sync`, and the mappings will be set up properly by the script compiler.
* Any stream that is specifically mapped, either explicitly with a `map` command or implicitly through a [`select`](#select--with) command, will not be affected by a `map namespace` command, even if the namespace matches.

## Open

Opens a connector, data source, or data sink.  Connectors read data into Pansynchro, or write it out to a destination.

If the connection is to a database, the data source and data format are inseparably linked, but for other connections this is not the case.  For example, it's possible to obtain JSON-formatted data from a wide variety of different sources, such as files on disc, REST APIs, or cloud storage buckets.  Because of this, for non-database data the connector deals with interpreting the data format, while a separate component called the *data source* (for reading) or *data sink* (for writing) deals with the data storage.

**Usage:**
<br>`open [name] as [type] for read with [dictionary], 'connection string'`
<br>`open [name] as [type] for write with [dictionary], 'connection string'`
<br>`open [name] as [type] for analyze with 'connection string'`
<br>`open [name] as [type] for source with 'connection string'`
<br>`open [name] as [type] for sink with 'connection string'`
<br>`open [name] as [type] for read with [dictionary], 'connection string', [source]`
<br>`open [name] as [type] for write with [dictionary], 'connection string', [sink]`
<br>`open [name] as [type] for analyze with 'connection string', [source]`

**Variables:**
<br>`name`: The connector, source, or sink being opened.
<br>`type`: The type of the connector, source, or sink.  This can be a database type, file format, or type of data location.  See the [[connection types|Connection Types]] page for a list of supported names.
<br>`dictionary` A reader or writer must be opened with a compatible data dictionary to describe its contents.
<br>`'connection string'` A string literal giving the configuration of the connector, source, or sink.  For SQL databases, this should be an ADO.NET connection string; see type-specific documentation for the details on other types.
<br>`source`: A previously-opened data source, for a connector that requires one.
<br>`sink`: A previously-opened data sink, for a connector that requires one.

**Notes:**

Sources and sinks, if needed, should be matched correctly with connectors.  Doing any of the following will raise a compile error:
* Attempting to open a database connection that does not need a source or sink with a source or sink.
* Attempting to open a connection that *does* need a source or sink without one.
* Attempting to open a reader or analyzer with a sink, or a writer with a source.
* Attempting to open a source or sink with another source or sink.


## Read

Reads data into a single `table` immediately, outside of a `Sync` command.

**Usage:**
<br>`read [table]`

**Variables:**
<br>`table`: A [data variable](#Data-Variable) of type `table`.


## Save

Saves a data dictionary to disc.  This is typically used to save the results of the [`analyze`](#Analyze) command.

**Usage:**
<br>`save [dictionary] to 'path/to/file'`

**Variables:**
<br>`dictionary`: The data dictionary to be saved.
<br>`'path/to/file'` represents a string literal defining the location to save the data dictionary file to.  If relative paths are used, they will be interpreted relative to the location of the current PanSQL script file.


## Script Variable

Script variables represent an individual datum.  (Unlike data variables, which represent entire data sets.)  Following the T-SQL model, their names are prefixed with the `@` symbol.  Variables allow the user to customize the behavior of a PanSQL data pipeline.  See [Variable Initialization](#Variable-Initialization) above for more details.

**Usage:**
<br>`declare @[name] [type]
<br>`declare @[name] as [type]
<br>`declare @[name] [type] = [value]
<br>`declare @[name] as [type] = [value]


## Select / With

Creates a data transformation using inline SQL.

**Usage:**  See [[data transformations|Data Transformations]] for an in-depth overview of inline SQL transformations and their limitations.<br>
```
select [field1], [field2]
from [sourceStream]
into [destStream]
```

```
with data as (
  select max(field1), max(field2)
  from [sourceStream]
  group by field3
)
select sum(field1)
from data
where field1 > field2
into [destStream]
```

**Notes:**

Unlike other commands, the `select` command can be split across multiple lines.  When the PanSQL parser sees a statement beginning with `select` or `with`, it accepts all input, including newlines and the names of other commands, until reaching the `into` clause, which is mandatory.  It then hands the result off to a specialized SQL parser for validation.  The `destStream` variable, as well as any sources named in the `from`, `join`, or `with` clause(s), must be previously-declared [data variables](#Data-Variable), or CTEs declared in the same `select` command.

This command is not order-sensitive; a `select` statement can be placed anywhere after the relevant data dictionaries have been loaded and before the `sync`, and the transformation will be set up properly by the script compiler.


## Sync

Executes a data sync operation, copying from a source connector to a destination connector, along with any transformations that have been declared.

**Usage:**
<br>`sync [source] to [destination]`

**Variables:**
<br>`source`: A connector previously opened `for read` by an [`open`](#Open) statement.
<br>`destination`: A connector previously opened `for write` by an [`open`](#Open) statement.

**Notes:**

The data dictionaries attached to the source and destination connectors control what will be synced.  If you wish to exclude certain tables from the sync process, exclude them from the dictionary and Pansynchro will ignore them.

The schemas defined by the source and destination dictionaries should match.  If [transformations](#Select) or [remaps](#Map) are done, the script compiler will verify this to some degree, but it's not possible to perfectly verify everything at compile-time.  If schemas are mismatched, a runtime error will occur when executing the pipeline.


-----

# Expressions

Values used by a script command are referred to as *expressions.*  Every expression has a data type, and represents either a simple value of that type, or a computation that can be done to produce a value.

## Expression kinds:

[Arithmetic](#Arithmetic) | [Cast](#Cast) | [Exists](#Exists) | [Function Call](#Function-Call) | [Identifier](#Identifier) | [Literal value](#Literal) | [Script variable reference](#Script-Variable-Reference)


## Arithmetic

Mathematical expressions, using an operator to act on two values, both of which can be any expression of any type that the operator makes sense for.  for example, `@count - 1` evaluates to 1 subtracted from a script variable named `@count`.  Assuming `@count` exists and is defined as a numeric type, this will work exactly as expected.

**Usage:**
<br>`[left] [operator] [right]`

**Variables:**
<br>`left`: An expression.
<br>`right`: An expression.  Should ideally be of the same type as `left`, or a compatible type.
<br>`operator`: An arithmetic or logical operator.

| Operator | Description | Type |
|----------|-------------|------|
| +  | Addition | Determined by operands |
| - | Subtraction | Determined by operands |
| * | Multiplication | Determined by operands |
| / | Division | Determined by operands |
| = | Equality check | bool |
| <> | Inequality check | bool |
| > | Greater than | bool |
| < | Less than | bool |
| >= | Greater than or equal | bool |
| <= | Less than or equal | bool |
| && | Logical AND | bool |
| \|\| | Logical OR | bool |
| & | Bitwise AND | Determined by operands |
| \| | Bitwise OR | Determined by operands |
| ^ | XOR | Determined by operands |

**Note:** At the moment, no operator precedence is defined; multiple arithmetic operations take place left-to-right.  This may change in future versions.  If precedence is required, it can be made explicit with parentheses around sub-expressions.


## Cast

Casts (changes or reinterprets) a value of one type as a different type.  For example, `cast ('10' as int)` will turn the string `'10'` into an int with a value of `10`.

**Usage:**
<br>`cast ([value] as [type])`

**Variables:**
<br>`value`: An expression.
<br>`type`: A type to convert `value` to.


## Exists

Tests to see if a SQL query returns any results.  Evaluates as `true` if the query returns at least 1 result, or `false` otherwise.  This is typically used as the condition for an [`if` statement.](#If)

**Usage:**
<br>exists([query])

**Variables:**
<br>`query`: A SQL query, like those used in [SQL transformations.](#select--with)  As a minor technical limitation that will likely be removed in later versions, the query must end with `into _`, formally denoting that the results do not end up in any `table`.

**Note:** To keep from reading data at unexpected times, all data variables used by the `exists` query must be typed as `table`.  The [`Read`](#Read) command can be used to load data into a `table` before querying it with `exists`.


## Function Call

Several built-in functions have been provided for the use of PanSQL scripts.  A function is called by using its name, plus a list of zero or more arguments inside parentheses.  Every function in PanSQL returns a value with a specific type, and thus a call to it acts an expression whose type is the type of the return value.

**Usage:**
<br>`[function]([args])`

**Variables:**
<br>`function`: The function to call.
<br>`args`: A comma-separated list of arguments to pass to the function.

A list of supported functions can be found [here](../PanSQL-Functions).


## Identifier

An identifier is simply the name of a script element, such as a variable, a stream, or a connector.  A valid identifier is any combination of letters, numeric digits, or the underscore character (`_`), with the exception that the first character cannot be a digit.  Some identifiers refer to values that contain other values, such as a data dictionary which contains multiple streams.  It is possible to access these sub-values by chaining multiple identifiers together with a dot, like so: `MyDictionary.MyStream`.


## Literal 

A literal is the simplest type of expression: one whose value is exactly its value as-written, which does not refer to anything else in the script to determine its value.  For example, the number `1` means exactly 1, the string `'Hello, world!'` means exactly that piece of text, and so on.

PanSQL supports three types of literals: numbers, [strings](#strings), and [JSON literals](#Json-and-interpolation).  It also supports interpolated JSON expressions, which are written like JSON literals but can contain expressions such as [variables](#Script-Variable-Reference) and [function calls](#Function-Call) as values.


## Script variable reference

Following T-SQL convention, script variables are named as simple [identifiers](#Identifier), prefixed with the `@` symbol, both [when they are declared](#Script-Variable) and when they are referenced in the script.