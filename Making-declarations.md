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
 * @return long
 * @argument int
 * @argument char
 */
long function_name(int number, char character);
```

Declared functions can be accessed from the `Loader` instance by its name. Example:
```python
loader = annotatec.Loader("lib.so", ["source1.h"])
loader.function_name(int_variable, char_variable)
````

### Structures declaration

This declaration defines a structure and its members as a type. Only one **plural** unit are available:
* `@member <member_type> <member_name>`: defines type and name of the structure's member.

Declaration example:
```c
/* @struct my_structure
 * @member int number
 * @member char character
 */
typedef struct {int number, char character} my_structure_t;
```

Declared struct can be used as a type. Example:
```python
inited_struct = loader.my_structure(
    0,    # int number
    'a'   # char character
)
```

Now this object can be passed to any function which takes such structure. For example, you have:
```c
/* @function take_struct
 * @return void
 * @argument my_structure
 */
void take_struct(my_structure_t *struct) { ; }
```
This function can be called by
```python
loader.take_struct(ctypes.pointer(inited_struct))
```