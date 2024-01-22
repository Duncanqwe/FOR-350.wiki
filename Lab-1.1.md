Class Github >  github.com/binaryz0ne/350 > Lab1A and Lab1A_Tool (download both using a web browser on your win64 vm)

bintest contains our samples
* Created by macaphy

You can drag and drop the files
* First thing you want to do is check the hash value
* you can do this with the powershell command line or with hashmyfiles or hashcalc
> * Put the answers in the chart provided in the labs, you can use a paragraph but it is easier to read
> * If something is suspicious or needs an explanation then you will need to write it out
> * suspicious does not mean malware
> * Quality over quantity

You can probably find a lot of strings in the hash files

fprint, strchr, malloc, calloc, ffush, fclose are all functions that are used in the code
* You will need to build out your own database of functions and such

we can assume that since the exe has fprint it will print something on our screen

If you have a program that contains CreateFileA it opens or creates a file

MSVCRT.dll is probably using the library for functions or such

* Doing this is one of the best ways to figure out what samples do

CreateMutexA

Change mintext length from 5 - 8 in filter, it takes everything that is 8 or more character
* make sure to experiment with different lengths

If the code of obfuscated (encoded or encrypted or packed) you wont get a lot or nothing out of it

If you have an exe and get nothing from a hash tool then it is obfuscated

Obfuscated does not always mean malicious, it can just be encrypted ssh keys or something like that

IOC = indicator of compromise, uniquely identifies a program

depending on the IOC you will need 1 or more IOC

you need to find something that is going to be very unique

You can find these IOCs and scan other computers to see if they were compromised

Try to gather 2 - 5 IOCs

When lookin at the hashes, careful for unicode vs ascii