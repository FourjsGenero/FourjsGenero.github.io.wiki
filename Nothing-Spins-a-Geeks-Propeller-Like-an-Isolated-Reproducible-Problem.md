If you want to get a good response to a support problem, remember this saying "Nothing Spins a Geeks Propeller Like an Isolated Reproducible Problem"

In practise, what does this mean?  It means create a small program that reproduces your problem.  Any investigation and subsequent fix can then be tested against this program.  This will make the support persons live easier and you may find they can then dedicate more time to fixing the problem, rather than trying to find the problem.

The "small" means that the developer can easily see the code or combination of code behind the issue and does not have to trawl through thousands of lines of code looking for the important lines.

The "isolated" means that the program is not reliant on other files to reproduce the issue.  The program can run with just the files that have been given.  

The "reproducible" means that the program reproduces the issue

The "spins a geeks propellor" means to get them excited and enthused.  Google image search on '"The Internship" hat' and note hat Vince Vaughan and Owen Wilson are wearing

From a Genero perspective this means 
- use SQLite in-memory database and include in example, code to create and populate a database with what is needed to reproduce issue (if problem is tied to particular brand of database then unload files to populate database tables)
- include schema, global, import files so that the program compiles
- if problem is contained to GDC, then a GDC log file maybe all that was required.  (IMHO one of the keys to the success of the GDC in the early 2000's was the ability to record and playback a GDC log if it was not doing what it should)

The advice in creating such an example is to A) start with a very small program that works and gradually add lines of code until you find the lines of code that result in the issue occurring.  The code in FGLDIR/demo can be used as a place to start or B) start with your large program and comment out lines of code until the issue disappears, and then break it down and create a small example with the lines that are left.

Sometimes you will find in creating such an example, you solve the issue

This concept is also know as a MCV example http://stackoverflow.com/help/mcve and a SSCCE example http://sscce.org/

