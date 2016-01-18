## Introduction

These steps apply if you are NOT using FourJs License Manager. 

If using Genero Studio, there is a GUI tool that does the equivalent of these steps.  You should still be familiar with these steps as you will need to use them at end-user sites where you do not install Genero Studio.

Before executing any licensing steps, you should follow the "Setting the Environment" step below to ensure that the environment is set correctly and you are licensing the installation you think you are.

## Setting the Environment 

Before you do any licensing steps, you should have the Genero FGL product installed and know the directory it is in.  You should cd to that directory

From this directory you should see a file named envcomp or similar (e.g.envcomp.bat, envcomp.csh).  Execute this file to set the minimum environment necessary.  This will ensure that the environment variable FGLDIR is set and add FGLDIR/bin to PATH etc so that you can execute commands in FGLDIR/bin and any licensing information is written to files beneath FGLDIR.

Your screen output should be similar to, version where product us installed may vary ...

    >$ echo $FGLDIR

    >$ cd /opt/fourjs/fgl/3.00.03
    >$ . ./envcomp
    >$ echo $FGLDIR
    /opt/fourjs/fgl/3.00.03

## Installing a Temporary License

Set the minimum environment as per above

Execute the following command
`fglWrt -l <LICENSE NUMBER>`

This will prompt you to enter the LICENSE KEY.  Enter the license key.

This will output the INSTALLATION NUMBER and prompt you do you want to enter the INSTALLATION KEY now.  Answer n.

Your screen output should be similar to ...

    >$ fglWrt -l TAB#ABCD1234
    
    Four Js License Manager Program
    
    This program must be run by root or by the user installing the software.`
    Enter your license number (e.g., XXX#AAAAAAAA) > TAB#ABCD1234
    
    Enter your license KEY                         > ABCDEFGHIJKL
    
    Your installation NUMBER is 'MNOPQRSTUV (X)'.
    
    Do you want to give the installation KEY now (y/n)? n
    
    A 30 day temporary license is now activated.

    You must now transmit the installation NUMBER to your vendor.
    They will give you the definitive installation KEY.
    
    Press RETURN to continue.
    
You have two things remaining.

Before you can a program, you will need to enter the maintenance key

Within the next 30 days you will need to formally activate the license


## Entering the Maintenance Key

When you first purchase a Genero license, you will receive the maintenance key in the initial e-mail

After that, every year, sometime after you have received and paid the maintenance invoice, goto the following link https://www.4js.com/en/support/registration#maintenance and enter your details into the "Online Maintenance" form.  The form will output your new maintenance key

Set the minimum environment as per above.

Enter the following command 

    fglWrt -k <MAINTENANCE KEY>




## Activating a Temporary License

Set the minimum environment as per above


