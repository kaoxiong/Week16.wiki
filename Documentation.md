# Compiling a software documentation

## Requirement 

* Access to sootsplash
* A "Build: Passing" project from github
* Knowledge on how to compile the software

### Accessing sootsplash
To gain access to sootsplash input following command and enter password for your account:
~~~shell
ssh -i path/to/user_rsa <username>@sootsplash.csci2461.com
~~~

### Picking project on github

I wanted something that I can use so I picked [Motion-Project](https://github.com/Motion-Project/motion)
a program that monitors the video signal and detects if the picture has changed


### Compiling the project

From Linux book chapter 16:
steps to take

1. Unpack the source code archive
2. Configure the package
3. Run `make` to build the programs
4. Run make install or a distribution-specific install command to install the package

Unable to do anything on sootsplash I attempt to simulate the steps I would take 
to compile and install the project on my linux os:

Unsure what to do I download the repository with the download zip link
Created and folder call motion and moved the zip file into that folder
#### Unpacking 
After downloading the zip and moving it to a folder I extracted the zip file
now I had a motion-master folder and inside was a bunch of file and more folders
following the 

#### Configure the package

There does not seems to be a configure file anywhere in the motion-master folder 
so I just skipped this step

#### Running `make`

I ran the `make` command in the motion-master folder and this is what resulted:
~~~shell
make: *** No targets specified and no makefile found.  Stop.
~~~
Unsure of what this means I skipped this step too

#### Running `make install`

The linux book instructed that we do a test installation first with the command:
~~~shell
make -n install
~~~
This resulted with the following:
~~~shell
make: *** No rule to make target 'install'.  Stop.
~~~
Unsure of what to do I decided to move on to the `make install` command

running the command 'make install' resulted in this:
~~~shell
make: *** No rule to make target 'install'.  Stop.
~~~

![](https://www.google.com/search?q=omg+face&client=ubuntu&hs=Yss&channel=fs&tbm=isch&source=iu&ictx=1&fir=1PoW2sriJ8IuAM%253A%252CjHMKB5M2oum2qM%252C_&usg=__TauCiad4l0ydzonGPEUYEPnpu5s%3D&sa=X&ved=0ahUKEwiMkPrDuNTaAhUFuVMKHWqfCcIQ9QEIKzAB#imgrc=1PoW2sriJ8IuAM:)

### Problem I had 

I did not have admin right on soot splash and because of this I was unable to do anything on 
soot splash so I just install the program on my linux os instead.