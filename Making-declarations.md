Declaration is a single source of information about things included into your library.

## How to make declarations?

You should enclose your declarations in `/* */` code block. Look for declaration examples below.

All declarations consists of **units**, which is some keyword (like `@member`) with a list of values separated by space. The first unit is always define declaration type. Units can be:
* singular: only one unit with such name can be presented in the declaration (e.g. return type of the function),
* plural: several units with such name can be used (e.g. members of the struct).

## Which types are supported?

Following declaration types are supported: functions, structs, enums, flags, variables, typedefs.

### Functions declaration

This declaration defines a function placed. It supports the following **singular** units:
* `@return <return_type>`: defines return type of the function.
**Plural** units:
* `@argument <argument_type>`: defines type of the single argument. All arguments should be placed in the same order they appear in C function declaration.

Declaration example:
```c
/* @function function_name
 * @return return_type
 * @argument argument1_type
 * @argument argument2_type
 */
```