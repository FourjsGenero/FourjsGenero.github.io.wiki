One common thing I see Genero developers do is when they call STARTLOG they pass a constant filename, so something like CALL STARTLOG("error.log")

The problem with this approach is that all errorlog information is written to a single file and it is hard to determine any errors.  

An approach you can use is to create a file for some combination of user, program, datetime, process-id.  e.g. CALL STARTLOG(_user_program_.log)  I like the _user_program_.log approach as it means if user X rings up and reports a problem in program Y, the first place you will look is at is X_Y.log

What approach you choose is upto you, but please realise you aren't forced to put a constant filename as argument to STARTLOG