1) String Length:
var txt = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
var sln = txt.length;

2)To locate string from String:
var str = "Please locate where 'locate' occurs!";
var pos = str.indexOf("locate");=7

The lastIndexOf() method returns the index of the last occurrence of a specified text in a string:
var str = "Please locate where 'locate' occurs!";
var pos = str.lastIndexOf("locate");=21

var str = "Please locate where 'locate' occurs!";
var pos = str.indexOf("locate", 15);=21   15 is the starting number

var str = "Please locate where 'locate' occurs!";
var pos = str.lastIndexOf("locate", 15);  =7
The lastIndexOf() method accepts a second parameter as the starting position for the search.

Remember that the lastIndexOf() method searches backwards, so position 15 means start the search at position 15, and search to the beginning.

Position 15 is position 15 from the beginning.

3)var str = "Please locate where 'locate' occurs!";
var pos = str.search("locate");=7
The search() method searches a string for a specified value and returns the position of the match

4)Extracting String Parts:
   slice(start, end)
substring(start, end)
substr(start, length)

i)slice() extracts a part of a string and returns the extracted part in a new string.

The method takes 2 parameters: the start position, and the end position (end not included).

This example slices out a portion of a string from position 7 to position 12 (13-1):

Example
var str = "Apple, Banana, Kiwi";
var res = str.slice(7, 13);  =Banana

var res = str.slice(7);=Banana, Kiwi
var res = str.slice(-12);  =Banana, Kiwi

ii)substring() is similar to slice().

The difference is that substring() cannot accept negative indexes.

iii)var str = "Apple, Banana, Kiwi";
var res = str.substr(-4);=Kiwi

5)Replace: The replace() method replaces a specified value with another value in a string:

Example
str = "Please visit Microsoft!";
var n = str.replace("Microsoft", "W3Schools");

<!DOCTYPE html>
<html>

<body>

<h2>JavaScript String Methods</h2>

<p>Replace "Microsoft" with "W3Schools" in the paragraph below:</p>

<button onclick="myFunction()">Try it</button>

<p id="demo">Please visit Microsoft!</p>

<script>
function myFunction() {
  var str = document.getElementById("demo").innerHTML; 
  var txt = str.replace("Microsoft","W3Schools");
  document.getElementById("demo").innerHTML = txt;
}
</script>

</body>
</html>

By default, the replace() method replaces only the first match.
By default, the replace() method is case sensitive. Writing MICROSOFT (with upper-case) will not work
To replace case insensitive, use a regular expression with an /i flag (insensitive)=
str = "Please visit Microsoft!";
var n = str.replace(/MICROSOFT/i, "W3Schools");
To replace all matches, use a regular expression with a /g flag (global match)=var n = str.replace(/Microsoft/g, "W3Schools");

6)Converting to Upper and Lower Case:
i)var text1 = "Hello World!";       // String
var text2 = text1.toUpperCase();  // text2 is text1 converted to upper
ii)var text1 = "Hello World!";       // String
var text2 = text1.toLowerCase();  // text2 is text1 converted to lower

7)Concat:
var text1 = "Hello";
var text2 = "World";
var text3 = text1.concat(" ", text2);

var text = "Hello" + " " + "World!"; = var text = "Hello".concat(" ", "World!");


8)String.trim()
The trim() method removes whitespace from both sides of a string:

Example
var str = "       Hello World!        ";
alert(str.trim());=Hello world

9)Extracting String Characters
There are 3 methods for extracting string characters:

charAt(position)
charCodeAt(position)
Property access [ ]

i)var str = "HELLO WORLD";
str.charAt(0);            // returns H

The charCodeAt() method returns the unicode of the character at a specified index in a string:

The method returns a UTF-16 code (an integer between 0 and 65535).

Example
var str = "HELLO WORLD";

str.charCodeAt(0);         // returns 72

ii)Property Access
ECMAScript 5 (2009) allows property access [ ] on strings:

Example
var str = "HELLO WORLD";
str[0];                   // returns H

10)**Converting a String to an Array:**
A string can be converted to an array with the split() method:

Example
var txt = "a,b,c,d,e";   // String
txt.split(",");          // Split on commas
txt.split(" ");          // Split on spaces
txt.split("|");          // Split on pipe


var txt = "Hello";       // String
txt.split("");           // Split in characters



