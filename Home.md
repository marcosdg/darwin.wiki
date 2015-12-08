Welcome to **darwin** -- a simple genetic algorithm implementation with a self-adaptative strategy.

This wiki provides additional information about the darwin project.

# Index
1. [About the C language](#1-about-the-c-language)
2. [About GNU Autotools](#2-about-gnu-autotools)
3. [Books](#3-books)
4. [Coding styles](#4-coding-styles)
5. [Other resources: blogs, guides, tutorials, videos](#5-other-resources-blogs-guides-tutorials-videos)
6. [Standards](#6-standards)
7. [Versioning system](#7-versioning-system)
8. [Tools](#8-tools)

### 1. About the C language
#### 1.1. Error handling
* [\__func\__ or \__FUNCTION\__](http://stackoverflow.com/questions/7008485/func-or-function-or-manual-const-char-id)
* [Errors and Exception Handling](https://msdn.microsoft.com/en-us/library/hh279678.aspx)
* [How to use assertions](http://ptolemy.eecs.berkeley.edu/~johnr/tutorials/assertions.html)

#### 1.2. Generic programming
* [Concatenation](https://gcc.gnu.org/onlinedocs/cpp/Concatenation.html#Concatenation)
* [Dynamic method dispatching](http://stackoverflow.com/questions/17621544/dynamic-method-dispatching-in-c)
* [Variadic macros](https://gcc.gnu.org/onlinedocs/cpp/Variadic-Macros.html#Variadic-Macros)
* [X Macro] (http://en.wikipedia.org/wiki/X_Macro)

#### 1.3. Organization
* [Should I use #include in headers?](http://stackoverflow.com/questions/1804486/should-i-use-include-in-headers)
* [What should and shouldn't be in a header file?](http://programmers.stackexchange.com/questions/167723/what-should-and-what-shouldnt-be-in-a-header-file)

#### 1.4. Random numbers
* [Seeding srand()](http://www.guyrutenberg.com/2007/09/03/seeding-srand/)
* [Using rand()](http://eternallyconfuzzled.com/arts/jsw_art_rand.aspx)

### 2. About GNU Autotools
* [Cleaning files](https://www.gnu.org/software/automake/manual/html_node/Clean.html#Clean)
* [Data files](http://stackoverflow.com/questions/9242524/data-files-with-gnus-autoconf-and-automake)
* [How to set a 'define' throught ./configure?](http://stackoverflow.com/questions/11883651/autotools-how-to-set-a-define-through-configure?rq=1)
* [Install data directory](http://stackoverflow.com/questions/6395148/install-data-directory-tree-with-massive-number-of-files-using-automake)

### 3. Books
* Calcote, John. (2010). *Autotools: A practitioner's guide to GNU Autoconf, Automake, and Libtool*. No Starch Press, Inc. ISBN 1-59327-206-5
* Kerninghan, Brian W. and Plauger, P. J. (1978). *The Elements of Programming Style (2nd Edition)*. Bell Laboratories. ISBN 0-07-034207-5
* Kernighan, Brian W. and Pike, Rob. (1999). *The Practice of Programming*. Addison-Wesley. ISBN 0-201-61586-X
* Maguire, Stephen A. (1993). *Writing Solid Code: Microsoft's techniques for developing bug-free programs*. Microsoft Press. ISBN 1-55615-551-4
* Vaughan, Gary V.; Elliston, Ben; Tromey, Tom; and Taylor, Ian L. (2010). *GNU Autoconf, Automake, and Libtool*. New Riders publishing. Online version available at <https://www.sourceware.org/autobook/>

### 4. Coding styles
* [ANSI C conding standards](http://www.jetcafe.org/jim/c-style.html)
* [GNU coding Standards](https://www.gnu.org/prep/standards/standards.html)
* [Linux coding style](https://www.kernel.org/doc/Documentation/CodingStyle)

### 5. Other resources: blogs, guides, tutorials, videos
* Schwarz, Keith. (2009). *Advanced Preprocessor Techniques*. Includes *Practical Applications of the Preprocessor: The X Macro Trick*. Retrieved June 1, 2015, from <http://www.keithschwarz.com/cs106l/spring2009/handouts/080_Preprocessor_2.pdf>
* Wheeler, David A. (2014, January 30). *Introduction to the Autotools (autoconf, automake, and libtool)*. Retrieved May 12, 2015, from <http://www.dwheeler.com/autotools/>


### 6. Standards
* [ANSI C (C89) Draft](http://port70.net/~nsz/c/c89/c89-draft.html)

**Note**: currently, darwin does not make use of any non-standard extensions of the C language.

### 7. Versioning system
* [Semantic versioning](http://semver.org/)

### 8. Tools
#### 8.1. Code building
* GNU build system:
  * [GNU Autoconf](http://www.gnu.org/software/autoconf/)
  * [GNU Automake](http://www.gnu.org/software/automake/)
  * [GNU Libtool](http://www.gnu.org/software/libtool/)
* [GNU Compiler Collection](http://gcc.gnu.org/)

#### 8.2. Code analysis
* [GNU Debugger](http://www.gnu.org/software/gdb/)
* [Valgrind](http://valgrind.org/)
