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

Here the complier sees that your array has 5 elements, and therefore will allocate an array of 5 things...in this case, integers.

To use the array, you also use the bracket notation.  The index is zero-based, meaning in our example above, `numbers[0]` is 1, `numbers[1]` is 2, and so on...`numbers[4]` is 5.  One common gotcha...if you try and access `numbers[5]`, your pointer falls off the edge of the array, and bad things happen.  Hangs, crashes, etc.  Same for any index *past* the size of our array.

Here's a simple sum example, using the array above:  
`int sum=0;`  
`int i;`  

`for (i=0; i < 5; i++)`  
`{`  
  `sum = sum + numbers[i];`  
`}`  

At the end here, sum should be 15 (1+2+3+4+5)

# sizeof()

c provides a useful utility mechanism to tell you how "big" something is...the sizeof() function.  This function returns how many bytes a given "thing" is.  For example, on the Arduino Uno, an int is 2 bytes (16 bits).
Meaning in the following code:  
`int myint;`  
`int intsize;`  
`intsize = sizeof(my_int);`  
intsize will be set to 2.  
###
You can also do the following for arrays.  Using our 5 element array above:  
`int numbers={1,2,3,4,5};`  
`int array_size;`  
`array_size = sizeof(numbers);`  
array_size will be set to 10.
###
(glenn...write the sizeof sketch and reference it here...)

# Pointers
## Pointer Declarations
A pointer is an address of a specified previously defined type.  You use the * in the definition to indicate a given variable is a pointer.  For example:  
`int *myptr;`  

myptr is a pointer to an integer.
Note that it hasn't been initialized yet...it's just "pointing" off into some random value.
## Pointer Usage
To initialize that pointer, we can use the & operator.  This tells the compiler to return the address of whatever it references.  Example:  
`int foo=5;`  
`int *myptr;`  

`myptr = &foo;`  

myptr will now be "pointing" at foo.  In order to use that value, we need to dereference the pointer using *.  Example:  
`*myptr = 7;`  

That line of code says "take whatever myptr was pointing at, and make it 7."  Meaning we just changed the value of foo without actually referencing it.
###
## String example...change "o" to "*"

A string is simply an array of characters...but the last character is set as a NULL  Here's an example:

char mystr[] = "Hello, world";

If we access this as an array, we'd see that:

`mystr[0] = 'H'`  
`mystr[1] = 'e'`  
`mystr[2] = 'l'`  
`mystr[3] = 'l'`  
`mystr[4] = 'o'`  
`mystr[5] = ','`  
`mystr[6] = ' '`  
`mystr[7] = 'w'`  
`mystr[8] = 'o'`  
`mystr[9] = 'r'`  
`mystr[10] = 'l'`  
`mystr[11] = 'd'`  
`mystr[12] = 0`  

Also remember that there's a difference between numbers represented as characters and actual integers.  For example the character '0' is actually the value 48.  That last 0 is *ACTUALLY* a zero, not the character 0.

So now, let's do something with our string...let's convert the 'o's to '*'s.  First, using array notation:
`int i;`  
`for (i = 0; i < sizeof(mystr); i++)`  
`{`  
`  if (mystr[i] == 'o') mystr[i] = *;`  
`}`  

Next, using pointer notation:
`char *ptr;`  
`ptr = mystr;`  
`while (ptr != NULL)`  
`{`  
`  if (*ptr == 'o') *ptr = '*';`  
`  ptr++;`  
`}`  

Two notes in the pointer version above:
* note if we just use mystr (no brackets), we get a pointer to the first element of the array.  

* using ++ to increment a pointer increments it by the size of the thing it's pointing to.  In our example, it's a one byte character, but if it was an integer pointer, it'd increment by 2 bytes.

##  This is complicated.  Why use pointers?
Pass by val/reference
smaller stuff on the stack.  


