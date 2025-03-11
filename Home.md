# Python Learning summary

## Loop format

`for i in range(var):`

this will create loop that will iterate as many times as the value of the var inside the range method

if we are noig to use the cariable i, we can use a _

`for _ in range(length):`



## OPEN FILES
there is a build it function called open, it will read the file using a  relative path to the terminal current directory, we can specify if we just want to read, append or write

`file = open ('file.txt', 'r')`  

now we can read from it using the read method

`content = file.read()`
`print(content)`
we can read a specific number of characters with read(5), for example it will read 5 characters

additionally, we can read the lines of the file with readlines method, this will provide a variable of the type list, with all the lines as elements of the list

`lines = file.readlines()`

`for line in lines:
    print(line)`

and we need to close the file to avoid useless consumption of resources
`file.close()`


### Open a file to write on it

`file = open ('file.txt', 'w')`  
`file.write(text + "\n")`

`file.close()`

### Open a file to write on it and read if needed
`file = open ('file.txt', 'w+')`  
`file.write(text + "\n")`

`file.seek(0,0)`  # this will restart the cursor to the start of the file

`file.close()`

### Open a file to append on it and read if needed
`file = open ('file.txt', 'a+')`  


## OPEN FILES with WITH

`with open("quotes.tx") as file:
  all_quotes = file.readlines()
  quote = random.choice(all_quotes)
print(quote)
`


## PATHLIB MODULE
this module can be used to find the absolute path where a Python file is running, in case you want to know where the script is running

`from pathlib import Path`   import the Path class

`script_dir = Path(__file__) ` get the full absolute path of the script running

`print(script_dir.parent)` Will print only the  parent directory where the script is located

`script_dir = Path(__file__).parent ` another way is to store the directory in the variable

## SMTP LIB 

This library is used to connect to a mail server and send emails from it.

`import smtplib`
`my_email = "heccosmetologa1@gmail.com"`
`password="ifwikfwgyminmfvj"`
`with smtplib.SMTP("smtp.gmail.com") as connection:`
        `connection.starttls()`
        `connection.login(user=my_email, password=password)`
        `connection.sendmail(`
            `from_addr=my_email, `
            `to_addrs="leonardog.sandoval@gmail.com", `
            `msg=f"subject: Today is {content}'s Birthday\n\n{mail_body}")`



## DATETIME MODULE

`import datetime as dt`

 to use the date time class, and the method now from the datetime class

`now = dt.datetime.now()`
`print(now)`

The now metthos has attributes like, year, day, month, hour, minute

`year = now.year`
`day = now.day`
`day_of_week = now.weekday()`

we can provide a date to the datetime module
`date_of_birth = dt.datetime(year=1995, month=12, day=15, hour=4)`


## API connections

`import requests`


`def get_quote():`
    `url = "https://api.kanye.rest"`
    `response = requests.get(url)`
    `response.raise_for_status()`
    
    `data = response.json()`
    `msg = data["quote"] `


some Apis will require parameters

`def is_night():` 

    `parameter = {`

        `"lat": MY_LAT,`

        `"lng": MY_LONG,`

        `"formatted": 0`

    `}`

    `sunset_api_url ="https://api.sunrisesunset.io/json"`

    `sunset_response = requests.get(sunset_api_url, params=parameter)`

    `sunset_response.raise_for_status()`

    `sunset_data = sunset_response.json()`

    `sunrise = int(sunset_data["results"]["sunrise"].split("T")[1].split(":")[0])`

    `sunset = int(sunset_data["results"]["sunset"].split("T")[1].split(":")[0])`

    `time_now = datetime.now().hour`

`     if time_now >= sunset or time_now <= sunrise:`

        `return True`



## TYPE HINT IN FUNCTIONs

When we create a Function we can pass arguments to the function, and we can also specify the type of those arguments and the type of the output when we return the output

`def function(age: int)  --> bool:`

   `if age >= 18:`

      `can_drive = True`

    `return can_drive`



## LIST COMPRENHENSION

List comprehension is a way to convert a list into another iterating on each elements of the original list. 
Basic Listcomprenhension
`new_list = [ i + 1 for i in original_list]`

this will create a new list from the original_list, and each element of the new is the result of adding 1 to each element of the original list.

LC accepts conditionals, deciding when to apply the process

`new_list = [ i + 1 for i in original_list if i > 10]`

and also accept else conditionals, but else needs to be added before the for.

`new_list = [ i + 1 if i > 10 else i for i in original_list]`
 


## string and list methods

to join of the elements of a list into a string

`snake_cased_char_list = ['a', 'b']`

`string = ''.join(snake_cased_char_list)`



to remove unwanted characters from the beginning or the end of a string


`string = "_a_b"`
`string.strip('_')`

## String Module
Python String module contains some constants, utility function, and classes for string manipulation

`import string`

`letters = string.ascii_letters`


print(string.ascii_letters)
print(string.ascii_lowercase)
print(string.ascii_uppercase)
print(string.digits)
print(string.hexdigits)
print(string.whitespace)  # ' \t\n\r\x0b\x0c'
print(string.punctuation)

## extend method

with extend() we can add elemets from an iterable to the end of a list

my_list = ['larch', 'birch']
tree_list = ['fir', 'redwood', 'pine']
my_list.extend(tree_list)

## range function

To create a sequence of digits in a list

my_list = list(range(0,10,1)
print(my_list)


## Random module

The choice() function from the random module takes a sequence and returns a random item of the sequence
random.choice(all_characters)  will give a random letter from all_characters string
random.random()  will give a number between 0 and 1

The algorithm on which random relies makes the generated pseudo-random numbers predictable. Therefore, although the random module is suitable for the most common applications, it cannot be used for cryptographic purposes, due to its deterministic nature.

Instead of importing random, import the secrets module. Then change the print() call to use secrets.choice(all_characters)


## RE Module
The re module allows you to use regular expressions in your code

The compile() function from the re module compiles the string passed as the argument into a regular expression object that can be used by other re methods.

The search() function from the re module analyzes the string passed as the argument looking for the first place where the regex pattern matches the string.

`pattern = re.compile('i')`

`quote = 'Not all those who wander are lost.'`

`print(pattern.search(quote))`


 the + quantifier means it should repeat **one or more** times.

`pattern = re.compile('l+')`

`quote = 'Not all those who wander are lost.'`

`print(pattern.search(quote))


the same result can be obtained without using the compile, for this we create the pattern to search and then use the search function from the re module

`pattern = 'l+'`

`quote = 'Not all those who wander are lost.'`

`print(re.search(pattern, quote))`

the findall() function from the re module. It's similar to search but it returns a list with all the occurrences of the matched pattern.

len(re.findall(pattern, password)) this will give you the amount of times it found the pattern in the password

### Regular expressions

Square brackets indicate a character class and match one character among those specified between the brackets. For example, ma[dnt] matches either mad, man, or mat

Character classes also allow you to indicate a range of characters to match. You need to specify the starting and the ending characters separated by an hyphen, -. Characters follow the Unicode order.

The caret, ^, placed at the beginning of the character class, matches all the characters except those specified in the class. pattern = '[^a-z]t'

The dot character is a wildcard that matches any character in a string — except for a newline character by default

If you need to match a character that has a special meaning in the pattern, such as . or +, you can escape it by prepending a backslash character, \. For example, this matches a literal plus sign: \+.

Python provides a particular type of string called raw string. Raw strings are prefixed with a r. The key distinction from regular strings lies in how they handle the backslash character: in raw strings, backslashes are treated as literal characters rather than escape characters. When writing regular expressions, using raw strings is a good practice, since they can usually contain a lot of \ characters. r'[0-9]' this is the same as r'\d'
The [^0-9] class is equivalent to \D
Alphanumeric characters can be matched with \w and non-alphanumeric characters can be matched with \W. [^a-zA-Z0-9] class can be replaced with \W

\w character class is equivalent to [a-zA-Z0-9_], it includes the underscore as it can be included in variable names

we can interpolate with f a variable in the raw string , in this case the symbols variable is equal to string.punctuation fr'[{symbols}]'


## All Function
all() is a built-in Python function that returns True if all the elements inside a given iterable evaluate to True. Otherwise, it returns False.
this code 
while true:
        generate a password

        specify constraints, and regex pattern for that constraint

        for constraint, pattern in constraints:
            if constraint <= len(re.findall(pattern, password)):
                count += 1
            
        if count == 4:
            break
Can be replaced using the all(), note that inside all() there is a list comprehension generating a temporary list of the boolean result of comparing

        if all(
            [
                constraint <= len(re.findall(pattern, password))
                for constraint, pattern in constraints
            ]
        ):
            break

we can save memory using generator expression. Generator expressions follow the syntax of list comprehensions but they use parentheses instead of square brackets.
        if all(
            constraint <= len(re.findall(pattern, password))
            for constraint, pattern in constraints
        ):
            break


if __name__ == '__main__':  This will guarantee that the code is only executed as a script itself not as a imported module


## Dictionaries

Dictionaries store data in the form of key-value pairs. A key is separated from the correspondent value by a colon. And each key-value pair is separated from the following pair by a comma:

my_dict = {
    'name': 'Michael',
    'occupation': 'Lumberjack'
}

Keys must be unique within a dictionary and they can be only immutable data types. This means you cannot use a list or another dictionary as keys.

You can access the data stored in a dictionary through its keys:

my_dict = {
    'name': 'Michael',
    'occupation': 'Lumberjack'
}

my_dict['name'] # 'Michael'
To add a new key-value pair after declaring a dictionary, you can indicate the key in the same way you would access an existing key, and set the value of the new key by using the assignment operator:

my_dict = {
    'name': 'Michael',
    'occupation': 'Lumberjack'
}

my_dict['country'] = 'Canada'

The same syntax can be used to change the value of an existing key.

copper = {
    'species': 'guinea pig',
    'age': 2
}
copper['food'] = 'hay'
copper['species'] = 'Cavia porcellus'

To iterate over the keys of a dictionary, you can simply put the dictionary into a for loop
for i in copper:
    print(i)

If you want to iterate over the values of the dictionary keys, one way is to use the .values() method.
for i in copper.values():
    print(i)

Finally, if you want to be able to go through the key-value pairs, you can use the .items() method
for i in copper.items():
    print(i)

.items() creates a data structures that stores each key-value pair in a distinct tuple. To iterate over the elements in those tuples you can add a second loop variable
for i, j in dict.items():
    print(i, j)

You can remove a key-value pair from a dictionary by using the del keyword:
del my_dict['occupation']



The list(dict) will create a list using the keys of the dict

my_graph = {
    'A': [('B', 3), ('D', 1)],
    'B': [('A', 3), ('C', 4)],
    'C': [('B', 4), ('D', 7)],
    'D': [('A', 1), ('C', 7)]
}

unvisited = list(my_graph) 
Result:
Unvisited: ['A', 'B', 'C', 'D']

With a dictionary comprehension, you can create a dictionary starting from an existing dictionary:
`key: val for key in dict}`
In the example above, val is the value that key will have in the new dictionary, and dict is the existing dictionary.

Dictionary comprehensions support conditional if/else syntax too
`{key: val_1 if condition else val_2 for key in dict}`

## MIN function
if you pass a list to min() this will will provide the smaller value of the list, or the first element in alphabetical order
list = ["a"."b"]
first_leter=min(list)

but we can also pass a function as argument we can modify the min criteria
weight = {"a": 10, "b": 5}
list = ["a"."b"]
first_leter=min(list,key=weight.get)

## ternary conditional
targets_to_print = [target] if target else graph