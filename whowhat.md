One thing I encourage you do in your applications is to create what I call a "whowhat" table.  As the name suggests, it is a database table that records **who** runs a program, and **what** programs are run.

At a minimum, the table has the following structure, you can add extra columns as you wish to record additional information

name     | desc
---------|------------------------------------------
id       | serial
user     | the name of the user running the program
program  | the program that the user is running
start    | the start date and time
end      | the end date and time

When a program starts, you insert a row into this table, recording the user, program, start datetime, and leave the end datetime as NULL. 

When a program finishes, you update this row with the endtime.

You now have a database table that can tell you ...

* who is running programs
* what programs are they running
* how long are they running program for
* what time of day is usage higher
* what programs were running at a certain time
* and more

You should also note that if a program does not exit normally, end will still be NULL.  You can either leave as is or perhaps enter data to indicate that the program did not exit normally.

With the user column, if you are using the concept of a system user, you will most likely want to also include the concept of your application user, so you may end up with two user columns, sysuser and appuser.  sysuser is known when the process starts, appuser can be updated if a user is required to enter a login/password.

Other column data you may to include is command line arguments, front-end types, where running from etc.

A smart implementation of this has the inserting and updating to this table in library functions that you call when a program starts and finished so you don't have to code anything with each program except for ensuring that your library functions are called when programs starts and exits.



