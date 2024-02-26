# Is Malware Analysis needed

Antiviruses and EDRs cannot tell you all everything about malware
* what happened before it was detected?
> * Information accessed
> * Compromised computers or credentials
> * Backdoors created
> * Use your computer (DDOS, SPAM, etc)

# Types of malware

### Downloader / Dropper

This Type of Malware downloads and installs other malware

A dropper and a downloader are different but are used interchangeably

a dropper is imbedded in the malware in the code, zip file, a file that is imbedded in another file
* It might be a file but it might also be a file, it may drop another payload into your systems memory

A downloader can happen at different stages

***

### Root Kit

Malware that conceals the existence of its code, process, resources (usually by manipulating the OS code)

Can Modifies task manager, in a way that when the actor runs the exe does not show up in task manager + more

Why are rootkits..?

***

### Worm

Malware that can create copies of itself and infect other computers in an automated fashion

A virus requires human interaction while a worm does not

You have a service running on your system or on the internet, you send piece of code or message and then based on the weakness it will execute the mal code it is called an exploit

***

### Botnet

A malware infested network or group of computers that can take orders/instructions from the malware author and execute them

***

### Ransomware

Malware tat encrypts your files then asks the computer owner to pay a fee to decrypt them

***

### Scareware

Malware that can frighten a user into buying a product they dont need

"Your computer is infected with malware xyz and you need to buy this product to stop it"

***

### Keylogger

Malware that steals your key strokes

***

### Trojan horse

Backdoor into your computer

***

### Backdoor

enables remote access computer

***

### Hack tools aka rat

Admin tools or programs that may be used by hackers to attack computer systems/networks

similar to botnet

C2 is a rat basically

***

### Adware

shows you ads to make money

# Analysis techniques

## Static

* Inspect binary for raw data 
> * basic static
* Decompile to examine code
> * Ida pro, geedra (they do not give you the exact code that the dev used)
> * advanced static

Pros

* get an idea of basic use without running the malware
* No risk unless there is a weakness in your OS

Cons

* Decompiled code is in assembly language
* Does not work for complex malware that used obfuscation/packing

## Dynamic

* Run, Trace & Analyze process
> * you will use a sandbox where you run the malware and see how it behaves and record it
> * Basic dynamic
* Debugger
> * A program where you run malware through it and control it completely, complete control, start, stop, modify
> * Advanced Dynamic

Pros

* Packed code can be analyzed
* Analysis is quick than static 

Cons

* Run time condition must be met precisely
* Anti-debugging code can make it difficult
* You will be infecting your machines

# PE FIles

### Static Linking DLL
has repositories but does not fit with every system and has to be tailored to each client

### [Dynamic Linking DLL](https://learn.microsoft.com/en-us/troubleshoot/windows-client/deployment/dynamic-link-library)
the system is searching for the...
### Load time linking
* once double click exe the system needs to know where exe is

### run time linking 
* when the threat actor or dev in the code loads a specific library `loadlibraryA`
* `GetProcAddress` retreves the function from the library

### ????
* Reference another code and load it in memeory and parse it 

# PE Tools
* pe-bear
* detect it easy

# [Malapi.io](Malapi.io)

# PEStuido
* main page
* hash values
* entropy: encryption
* cpu : bit exe
* tooling: what was used to make it

file headers:
compile date

indicators:
you can use this to identify this program

Optional headers:

directories:
directories available

sections:
vertically listed
show each section entropy value
if the section starts with UPX that will indicate it is packed


libraries:
flags suspicious dlls

imports flags:
pulls all functions and flags suspicious ones
Tell you where each of them is being pulled from

Key loggers can use `GetDesktopWindow`

Resources:
shows the different languages that the application is in under the language column

Strings:
shows all strings including ones that have been flagged


Indicators:

If you see a few amount of imports it suspicious but dont be fooled

packed exe:
```
VirtualProtect
LoadLibrary
GetProcAddress
```

# Packers

## UPX
```
cd <UPX location>
upx.exe -o <location of file you want to compress>
```

##

# detect it easy

file info > signatues > (search crypto) it will show crypto

CLR Execution Model

Regshot download then fkt image > users > downloads > regshot

ps C:\users\etyhan\downloads|sysinternalssuite2> notepad C:Users\ethan\Downloads\VSC\VSCMount.zip:Zone.Identifier