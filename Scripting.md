# Python
## Functions
int(N) to display the integer of a string<br>
float(N) to display the floating point number of a string<br>
str(N) to convert the number to a string<br>
type(VARIABLE) to return the type of a variable<br>
round(VARIABLE) to round the variable to the nearest integer<br>
input("STRING") to get user input displaying the string<br>
list(STRING) to return a list of characters in a string<br>
range(START,END-1,STEP) to display a range of numbers<br>
len(VARIABLE) to display the length of a variable

math.ceil(VARIABLE) to round the variable to the nearest highest integer<br>
math.floor(VARIABLE) to round the variable to the nearest lowest integer

STRING.upper() to convert into uppercase<br>
STRING.lower() to convert into lowercase<br>
STRING.title() to convert the first letter of each word into capital<br>
STRING.capitalize() to convert the first letter of a sentence into capital<br>
STRING.strip() to remove the leading space and the trailing space<br>
STRING.lstrip() to remove the leading space<br>
STRING.rstrip() to remove the trailing space<br>
STRING.isalpha() to check if it contains only alphabets<br>
STRING.isalnum() to check if it contains alphabets and numbers<br>
STRING.isupper() to check if it is in upper case<br>
STRING.islower() to check if it is in lower case<br>
STRING.isnumeric() to check if it is a number<br>
STRING.count(“PATTERN”) to check the number of occurrences of a pattern<br>
STRING.index(“PATTERN”) to check the index of a pattern<br>
STRING.find('X') to return the index of element X<br>
STRING.format(PATTERN) to replace the placeholder {} in the string with the pattern<br>
STRING[START:END:STEP] to print a substring<br>
STRING[::-1] to reverse a string

SET.add('ELEMENT') to add an element to the set<br>
SET.remove('ELEMENT') to remove an element from the set<br>
SET.pop() to remove random elements from the set

LIST[START:END:STEP] to do slicing in the list<br>
LIST.remove(ELEMENT) to remove the 1st occurrence of the element from the list<br>
LIST.append(ELEMENT) to add an element to the list<br>
LIST.insert(INDEX, ELEMENT) to insert an element to the list at the mentioned index<br>
LIST.pop() to remove the last element in the list and display it<br>
LIST.pop(N) to remove an element in index N and display it<br>
LIST.reverse() to reverse the list elements and save it<br>
LIST+[ELEMENT] to add an element to the list temporarily

DICTIONARY[“KEY”] to retrieve the value of the key<br>
DICTIONARY[“KEY”] = “VALUE” to enter new data / update existing data<br>
DICTIONARY.keys() to display the keys of a dictionary<br>
DICTIONARY.values() to display the values of a dictionary<br>
DICTIONARY.items() to display the key value pairs of a dictionary<br>
DICTIONARY.pop('KEY') to remove the associated key value pair and display the value of the key<br>
DICTIONARY.clear() to clear all the key value pairs of a dictionary

sys.maxsize - to display the maximum value of an integer<br>
sys.float_info.max - to display the maximum value of a float
## Keywords
del DICTIONARY[“KEY”] to remove the key value pair<br>
global VARIABLE to refer to a variable before changing it<br>
Super keyword to refer to parent properties / methods in a child class
## Operators
% is for modulo<br>
** is for exponentiation<br>
\+ is for string concatenation<br>
// is for quotient
## Syntax
SET = { ELEMENT1, ELEMENT2 }<br>
LIST = [ ELEMENT1, ELEMENT2 ]<br>
TUPLE = ( ELEMENT1, ELEMENT2 )<br>
DICTIONARY = { KEY:VALUE, KEY_2:VALUE_2 }<br>
def FUNCTION():<br>
## Trivia
Loosely typed as we don't need to end each statement with a semicolon<br>
Set is unordered<br>
List is ordered, mutable. Tuple, String are immutable<br>
return statement is used by function to return the value<br>
function name should start with lowercase. class name should start with uppercase<br>
function in a class should've at least one argument<br>
self is replaced by the actual object<br>
\_\_init\_\_ is the default constructor and is called for every object created, used to inherit properties of a parent object<br>
Pass parent class as an argument to the child class<br>
Overriding - Calling parent method with the same name in child<br>
Overloading - Calling method with the same name but different arguments<br>
In list referencing, changes in one list will impact the other<br>
try, except, finally blocks are used for exception handling<br>
Triple double / single quotes to initialize a multi-line string