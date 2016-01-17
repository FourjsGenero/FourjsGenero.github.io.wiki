##Why Have Licensing
* Protect our Investment
* Allow you to conduct your business with certainty - No follow-up audit with demands for payment for inadvertent breach of license conditions

##Types of Licenses
* Development - Allows you to compile (fglcomp) and execute (fglrun) a Genero program
* Deployment - Allows you to execute (fglrun) a Genero program

##Other Types of License Variation
* Evaluation / Demo - Date limited, will not allow compilation or execution after a certain date.
* Backup / Disaster Recovery - Intended for use on a backup/high availability server.  Should not be used for a training/QA server

##When do I need to reactivate a license?
* The server Genero is installed on changes - DO NOT expect to copy our licensed software from one server to another server and expect it to function
* The directory of the Genero installation changes - DO NOT expect to copy our licensed software from one directory to another directory and expect it to function 

_(you may also need to reactivate if some hardware changes on the server, or directory inode structure changes, or a major patch of the kernel occurs etc)_

##Temporary Licenses
* When installing a Genero license, a license will first be installed temporarily.  You then have 30 days to formally activate the license
* Your business should always be able to function using a temporary license using the license number and license key given to you when you purchase the Genero license - your business should not come to a grinding halt due to a Genero license issue (exception to this is free licenses which maybe date limited)

## License Measurement
* User based - Payment and usage based on the number of concurrent users
* CPU based - Payment and usage based on the characteristics of the server

## License Measurement - Number of Users
* GDC will consider a user to be concurrent if they are using the same GDC executable on the front-end client
* GWC will consider a user to be concurrent if child program launched from parent program
* Each running Genero Web Service program will be counted as a user
* A license will be released when a program terminates normally - Unexpected termination can lead to a license being consumed longer than anticipated e.g. front-end crash, web browser tab being closed.  In those instances, a license will be recovered eventually by a timeout process that will stop a fglrun process if it believes its front-end has died, or a process that periodically checks for each license being consumed that the fglrun process is still running

## License Measurement - Web Services
* Each running web service server program is the equivalent of 1 user
* If the number of users is exceeded, a web service program will be queued rather than blocked
* For each individual web service, it is possible to control the maximum number of licenses consumed by that web service

## License Measurement - CPU
* Imprecise science due to virtualization, threads etc - Definitive measure is to install Genero and run a script "fglWrt -a cpu" 
* If CPU license installed is too small for server, license will fallback to 100 users per number of CPU's specified in license - install a 4 CPU license on 8 CPU server, this will fallback to be a 400 user license
* Consider virtualization - a 4 CPU server that is both a database and Genero applications will require a 4 CPU license.  If you virtualize this same server to a 2 CPU server for the database and a 2 CPU server for the application, this will require a 2 CPU license.

## License Variations

(Licensing can be an imprecise science.  There are some exceptions where we are prepared to work with you to come to a fair and sound commercial decision)

* 3-1 License - If you use a non Genero program as your main menu then a difference between desktop and web front-ends, is that your desktop programs will not consume additional licenses whilst your web programs will consume an additional license.  A 3-1 license allows you to pay for X licenses, but in actual fact receive 3X licenses.  This is based on the assumption that your average user will launch 3 Genero programs from this portal and using desktop only 1 license would be consumed, whilst with web 3 licenses will be consumed

* ??? License - some servers when they virtualize alter some of the values that are used to check that the license is being used on the server that it is installed on.  It is possible to get a license that omits the checks against these values.  This is known to occur with Solaris Zones.



