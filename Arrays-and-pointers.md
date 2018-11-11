# Declarations and Usage - a definition
A declaration is where you define a given variable.  
You can then use the variable later in your code.  
Declarations have one syntax; the usage has another.

# Variable Declarations
A standard variable declaration has the following form:  
`TYPE VAR_NAME`  
Where:
*  TYPE is the type of the variable...int, float, char, or something that someone else has "typedefed" (like a CRGB).
* VAR_NAME is the user defined variable name.  You get to pick, but you can't use a reserved keyword (you can't call something "int")  


Example:

`int counter;`  

Note you can also "set" the variable in the declaration by using the equals sign.  Example:  
`int counter=0;`
## Simple Arrays
If you want to make an array, you use brackets in the definition.  The number inside of the brackets tells how many of the "thing" to store...for example:

`int numbers[5];`

This makes an array of 5 integers. 

You can "set" the array in it's declaration by using equals and curly braces.  Example:  

`int numbers[5]={1,2,3,4,5};`


Note you don't need to specify a size if you are doing a set...the compiler will figure it out for you.  Example:
`int numbers[]={1,2,3,4,5};`

Here the complier sees that your array has 5 elements, and therefore will allocate an array of 5 things.





