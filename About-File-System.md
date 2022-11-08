### What is File?
A file is collection of related information that is recorded on secondary storage!
It is an basically a sequence of bits,bytes,lines or records and the meaning of which is defined by the creator and user.
it is stored in non-volatile storage so after reboot the information of the file should not erased.

### What is File System?
For user point of view a file is nothing but the Music file,viedo file,document file etc but from OS point of view the files are stored in Hard Disk or SSD.
We can perform some basic operation like read,write,delete etc

### What are the File Types??
So file type will be decided based on the which type of the data is been stored like .exe or .com file consist of the ready-to-run machine language program n like .bat file consist of the commands that will run through the creating program.
We design the file system in the way that the OS should recognize its type and it supports that file system so that it will be easily for OS to operate iy.


### How it is work?
let say we have one Document file like .doc so whatever the info we stored into it that it will stored into memory in the form of 1's and 0's.
Files are stored into the HD hard Disk.In the HD the data stored in the Sector format that each sector stored the data of that file in the logical way.
In the memory the data is stored in the two format contiguous and non-contiguous way.
Contiguous way data will be stored on after the other but we can start storing the data anywhere we want.
In non-contiguous way we can stored each part of data in un-order way.

Linux File System
it is defined by the FHS.
The Filesystem Hierarchy Standard (FHS) is a reference describing the conventions used for the layout of a UNIX system.In the FHS, all files and directories appear under the root directory /, even if they are stored on different physical or virtual devices.
so many directories like /bin,/sbin,/temp etc all there we can access through the command

