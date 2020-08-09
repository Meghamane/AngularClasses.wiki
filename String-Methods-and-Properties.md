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
The search() method searches a string for a specified value and returns the position of the match:

