# Welcome to the G.A.P.E. manual

[[https://github.com/huibert7/G.A.P.E.-Global-Applesoft-Program-Editor-/blob/master/Documentation/Screenshots/Welcome Screen.png|alt=Welcome Screen]]

The manuals are also available in PDF format.

* [English](https://github.com/huibert7/G.A.P.E.-Global-Applesoft-Program-Editor-/blob/master/Documentation/Manuals/GAPE_Manual(English).pdf)
* [French](https://github.com/huibert7/G.A.P.E.-Global-Applesoft-Program-Editor-/blob/master/Documentation/Manuals/GAPE_Manual(Francais).pdf)
* [Spanish](https://github.com/huibert7/G.A.P.E.-Global-Applesoft-Program-Editor-/blob/master/Documentation/Manuals/GAPE_Manual(Espanol).pdf)

# Control commands
These commands are triggered by simultaneously pressing the CTRL (ConTRol) key and a second one. Control commands can only be invoked when the cursor is blinking on the first column of the screen.

Here is a list of the available control commands along with their associated key.

## The DOS commands
These functions provide quick access to common DOS functions. If you need to use other DOS. commands, you will have to do so from the default Applesoft BASIC prompt, after leaving G.A.P.E. (see the Quit command).

* CTRL-C: CATALOG
* CTRL-D: DELETE
* CTRL-L: LOAD
* CTRL-S: SAVE

All these commands work exclusively with Drive 1. If you want to work with Drive 2, you need to exit G.A.P.E. (see the QUIT command).

G.A.P.E was designed with DOS 3.3. in mind and therefore will not recognize disks formatted with previous versions of this OS or with the PRODOS Operating System.

### The QUIT command
By pressing CTRL-Q you can exit the editor and return to the familiar Applesoft prompt. This is a command that you will use very often since you will need to quit G.A.P.E. in order to execute your Applesoft program. Returning to the G.A.P.E. editor is very simple, just type the following command: **& &lt;CR&gt;**

### The NEW command
This command erases the Applesoft BASIC application currently stored in memory. Since this cannot be undone, G.A.P.E. asks for confirmation before it executes the command (press Y to confirm or N to cancel the operation).

**Example**
```
Type:		CTRL-N
Displayed:	NEW: OK? (Y/N):
Type:		Y
Type:		T <CR>
Displayed:	NO PROGRAM IS LOADED	(The program has been erased)
```
[[https://github.com/huibert7/G.A.P.E.-Global-Applesoft-Program-Editor-/blob/master/Documentation/Screenshots/NEW Command.png|alt=NEW Command]]

# Position commands
Unlike Applesoft BASIC which treats your program simply as an unconnected collection of program lines, G.A.P.E. treats your program as a file. That is what gives G.A.P.E. its power to quickly move within your program and the reason why it has the word “GLOBAL” in its name.
 G.A.P.E. always point to a program line which is considered the “current” line. Position commands allow you to change the line G.A.P.E. points to.

We will use the following sample program to illustrate how these commands work:

```
10 HOME
20 INPUT “ENTER THE ANGLE IN RADIANS”;A 
30 A=(A*180)/3.14
40 PRINT “ANGLE IN DEGREES = “;A
50 END
```
## The TOP command
This command moves the pointer to the first Applesoft BASIC program line and displays it.

**Example**
```
Type:		TOP<CR>
Displayed:	TOP
		10  HOME
	  	: VTAB 10
	  	: HTAB 5
```
## The BOTTOM command
This command moves the pointer to the last Applesoft BASIC program line and displays it.

**Example**
```
Type:		BOTTOM<CR>
Displayed:	BOTTOM
		50 END
```
## The NEXT command
This command moves the pointer X program lines up or down (depending on the sign of X) and displays it.

The syntax for this command is as follows:

	N<EXT> <-> <NUMBER>

**Example**
```
Type:		TOP<CR>
Displayed:	TOP
		10  HOME
		  : VTAB 10
		  : HTAB 5
Type:		N<CR>
Displayed:	20 INPUT “ENTER THE ANGLE IN RADIANS”;A
Type:		N 2<CR>
Displayed:	40 PRINT “ANGLE IN DEGREES = ”;A
Type:		NEXT 5<CR>
Displayed:	BOTTOM                  (The program has reached the “bottom”)
		50 END
Type:		N -2<CR>
Displayed:	30 A= (A*180)/3.14
```
## The LINE command
This command moves the pointer to a specified program line number.

The syntax for this command is as follows:

	L<INE> <NUMBER>

NUMBER is a 16 bits integer (between 1 and 65535).

**Example**
```
Type:		B<CR>
Displayed:	BOTTOM
		50 END
Type:		L 10<CR>
Displayed:	10  HOME
	 	  : VTAB 10
	 	  : HTAB 5
```
## The PRINT command
This command prints a certain number of program lines, starting with the line currently pointed to by G.A.P.E.

The syntax for this command is as follows:

	P<RINT> <NUMBER>

NUMBER is a 16 bits integer (between 1 and 65535). By default, its value is 65535. Therefore, if no NUMBER is provided, G.A.P.E. will print all the program lines until it reaches the end of the Applesoft BASIC program.

**Example**
```
Type: 		T<CR>
Displayed:	TOP
		10  HOME
		  : VTAB 10
		  : HTAB 5
Type:		 PRINT 2<CR>
Displayed:	10  HOME
		  : VTAB 10
		  : HTAB 5
		20  INPUT “ENTER THE ANGLE IN RADIANS”;A
Type:		PRINT<CR>
Displayed:	20 INPUT “ENTER THE ANGLE IN RADIANS”;A
		30 A=(A*180)/3.14
		40 PRINT “ANGLE IN DEGREES = “;A
		50 END
		BOTTOM.               (The program has reached the “bottom”)
```
## The PP (PinPoint) command
This command helps the programmer to see the line he/she is editing in context. It displays the two lines preceding and following the current line, without modifying the G.A.P.E. pointer.

The syntax for this command is as follows:

	PP

**Example**
```
Type:		L 30<CR>
Displayed:	30 A=(A*180)/3.14
Type:		PP<CR>
Displayed:	10  HOME
		  : VTAB 10
		  : HTAB 5
		20 INPUT “ENTER THE ANGLE IN RADIANS”;A
		30 A=(A*180)/3.14
		40 PRINT “ANGLE IN DEGREES = “;A
		50 END
```
# Programming tools

## ESCape key
Typing a long BASIC program can be a tedious, error-prone task, specially for those of us who aren’t great typists. Even for those who master their keyboard perfectly, productivity can be greatly enhanced by reducing the number of keystrokes required to enter a program. That is why G.A.P.E. provides a system to type in any of the Applesoft BASIC keywords by just pressing two keys (ESC followed by the key corresponding to the desired keyword).

Here is a list of all the Applesoft keywords that can be quickly entered by using the ESCape key with their corresponding shortcut.

This list contains a lot of BASIC keywords and that is why I have tried to make it as easy as possible to remember. In general, the first letter of the Applesoft function name matches the key that needs to be pressed in order to invoke it. However, there are exceptions because there are some function names that start with the same letter (i.e. PEEK and POKE). In those cases I have tried to group function names by themes. For example, PEEK, POKE and CALL (advanced functions for users who have a deeper knowledge of how the computer works) have been assigned consecutive letters, which should make them easier to memorize.

**Restrictions**<br>
The ESCape functions are not available in EDIT mode since that key has a different use in that mode. This is something that we will discuss later on in this manual.

## The AUTO command
When writing a new Applesoft BASIC program it can be tedious to have to write a new line number every time you want to enter a new line. This command streamlines the whole process.

The syntax for this command is as follows:

	A<UTO> LINE,<INCREMENT>

LINE is a 16 bits integer (between 1 and 63999).
INCREMENT is a 8 bits integer (between 1 and 255).

Once you execute this command, every time you press the space bar at the beginning of a new line, the number of that line will be entered automatically for you. All you have to do is type the code and press RETURN at the end of the line.

**Example**
```
Type:		AUTO 10,5<CR>
Displayed:	>
Type:		<SPACE>
Displayed:	>10
Type:		HOME:CLEAR<CR>
Type:		<SPACE>
Displayed:	>15
```

## The AUTOFF command
This command disables the AUTO mode.

The syntax for this command is as follows:

	AUTOF<F>

**Example**<br>
First execute the previous example, then:
```
Type:		AUTOFF<CR>
Displayed:	>
Type:		<SPACE>
Displayed:	> 	(AUTO mode has been disabled)
```
## The COLUMN command
Sometimes, when writing a program you may need to center some text on the screen within a PRINT statement. In those cases it can be useful to easily know how long your text is or on what column you are typing. To solve this issue, the COLUMN functions adds a line of numbers on the penultimate line of the screen.

The syntax for this command is as follows:

	C<OLUMN>

[[https://github.com/huibert7/G.A.P.E.-Global-Applesoft-Program-Editor-/blob/master/Documentation/Screenshots/COL Command.png|alt=COL Command]]

**Note**<br>
Since column numbers are placed below the cursor (in a protected area of the screen) there is no risk that you could erase them accidentally or that they could interfere with anything you type.

## The NOCOLUMN command
Disables the COLUMN mode and unlocks the penultimate line of the screen.

The syntax for this command is as follows:

	NO<COLUMN>

## The H$ command
Applesoft BASIC only works with decimal numbers. However, most of the technical documentation available for the Apple II uses hexadecimal to represent the location of ROM routines and significant memory locations. That is why is really handy to have a quick way to convert hexadecimal values into decimal. That is exactly what the H$ function does.

The syntax for this command is as follows:

	H$ VALUE

VALUE is a 16 bits hexadecimal integer (between 0 and FFFF).

**Example**
```
Type:		H$E5<CR>
Displayed:	=229
Type:		H$C050
Displayed:	=49232
```
## The SEARCH command
Once a program reaches a certain size it may become quite hard to remember on what line a particular code fragment is located. This command solves this problem by searching your program for a particular string of characters, starting from the “current line”. Every time a match is found, G.A.P.E. will list the line of code.

The syntax for this command is as follows:

	SEARCH STRING</NUMBER>

STRING	is a string consisting of less than 128 characters.
NUMBER	specifies the number of program lines over which search will be performed. By default its value is 255. NUMBER is an 8 bit value comprised between 1 and 255.

**Note**<br>
After completing the search, G.A.P.E. will point to the last line that was searched for the specified string.

**Example**<br>
Enter the following program:
```
Type:		T<CR>
Displayed:	10 HOME
Type:		S HO<CR>
Displayed:	10 HOME
		20 INPUT “HOWDY ?”;A$
		BOTTOM     (G.A.P.E. found HO in lines 10 and 20 before hitting the end of the program)
Type:		T<CR>
Displayed:	10 HOME
Type:		SEARCH B$<CR>
Displayed:	BOTTOM	(G.A.P.E did not find the string B$)
```
# Editing a BASIC program line
This is the medular part of the functionality provided by G.A.P.E. because it improves significantly the way in which Applesoft BASIC program lines can be edited. In fact, Apple does not really provide a system to edit BASIC program lines. They expect you to re-enter them completely and this is a complete waste of time. With G.A.P.E. you no longer have to type everything over and over again. Making changes to an existing line is quick and easy.

## The EDIT command
This command unsurprisingly allows you to quickly and easily edit a program line. G.A.P.E. will display the line in the very same way the PRINT command would, using improved text formatting that makes the code easier to read. This is important because it simplifies editing long program lines and provides consistency with printed program listings (if you have a printer).

The syntax for this command is as follows:

	E<DIT> <LINE>

LINE contains an integer value between 1 and 63999 (those are the valid line numbers in Applesoft BASIC). If a LINE number is not provided, EDIT will edit the line currently pointed to by G.A.P.E.

After entering the EDIT command, G.A.P.E. will display the line to edit and the cursor will be placed just after the line number, waiting for a command. The following table displays all the commands available while in EDIT mode.

**Note**<br>
Both in EDIT and in TYPE mode, right and left arrow keys work as expected and allow you to move the cursor over your line of code. The only difference is that you will not be able to move past the last character in that line. In addition you will not be able to use the I (Insert) command once your line of code has reached the 250 characters limit.

On the bottom line of the screen, while in EDITing a line of code, G.A.P.E. will display a message indicating which mode is currently active (EDIT: COMMAND or EDIT: TYPE).

# Printing
G.A.P.E. would be quite useless if it didn’t allow to print a listing of your Applesoft program. That is why it provides a way to route the screen output to a device connected to your Apple II through an interface card installed in one of the available slots.

## The PR# command
This command activates the device connected to a specified slot (1 to 7) through an interface card. In general serial or parallel interface cards used to connect printers are installed in slot number 1.

The syntax for this command is as follows:

	PR#NUMBER

NUMBER is a 8 bits integer (between 0 and 7).

**Example**
```
Type:	PR#1<CR>
Type:	T<CR>
Type:	P<CR>.            (Prints the whole program on the printer)
```
**Note**<br>
In order to route the program’s output back to the screen just use: PR#0

# Appendices

## Appendix A - Error Messages

## DOS error messages
These error messages appear on the last line of the screen. For additional information about these errors please read Apple’s DOS 3.3 user manual. The most frequent DOS errors you may get are the following:

**FILE NOT FOUND**<br>
You computer can’t find the specified Applesoft program on the floppy disk. You may have misspelled the name of the program or inserted the wrong floppy disk.<p>
**I/O ERROR**<br>
The computer cannot read the data from the floppy disk. The magnetic media may be damaged or you may have failed to properly close the drive’s lid.<p>
**DISK FULL**<br>
Your floppy disk doesn’t have enough free space to save your program.<p>
**WRITE PROTECTED**<br>
You tried to write data to a write-protected floppy disk. Remove the write-protect tab before saving your program.<br>

## G.A.P.E. error messages

**SORRY**<br>
G.A.P.E couldn’t understand the command you entered. You probably misspelled the name of the command. Please check the syntax of the command you want to use.<p>
**NO SUCH LINE**<br>
The line you want G.A.P.E. to point to doesn’t exist.<p>
**BAD ARG #**<br>
You have provided an incorrect argument value to a command. Please check the syntax of the command you want to use. The argument value may be out-of-bounds.<p>
**TOP**<br>
You have reached the first line of the program.<p>
**BOTTOM**<br>
You have reached the last line of the program.