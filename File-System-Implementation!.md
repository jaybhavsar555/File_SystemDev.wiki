## File System Implementation
Clearing the concept with help of VSFS(Very Simple File System)
We can understand the file System in the terms of two aspects 
* Data Structure: What types of on-disk structures are utilized by the file system to organize its data and meta-data!
* Access Methods: How OS kernel maps the system calls for fs function open(),read(),write().

To understood Fs in the perspective of the DS
We now develop the overall on-disk org of the DS of the VSFS.
for that we need to divide the Disk into Blocks

![image](https://user-images.githubusercontent.com/71213629/203134834-62c44db6-c145-45ba-8df1-e598dba72293.png)

so it basically 8* 8 block where each block are part into 8([0-7] address)
to build fs we need to store user data in which 56 of 64 block consist of the user data(data region) 
to track the information of the each file we need to stored the meta data of that file.

![image](https://user-images.githubusercontent.com/71213629/203999204-fedbb8bf-e5ec-475a-8f73-4b6c28425e62.png)

from the above image as we can see that 5 blocks are aligned for meta data so each inode can have 128 or 256 bytes of information of the file.

So we have 64-blocks partition to store any files into the file system.
One primary component that is still needed ,is some way to track whether inodes or data blocks are free or allocated. Such allocation structures are thus a requisite element in any file system.
To track we use Bitmap as for data bitmap and inode bitmap. A bitmap is kind of data in the form of 1/0 to show that success/fail, on/off.
SuperBlock contains information about file system , how many nodes are allocated for inodes and data blocks and it includes a magic num of some kind to identify the file system type.

Thus, when mounting a file system, the operating system will read
the superblock first, to initialize various parameters, and then attach the
volume to the file-system tree. When files within the volume are accessed,
the system will thus know exactly where to look for the needed on-disk
structures.

![image](https://user-images.githubusercontent.com/71213629/204037259-28842300-d291-49dd-8ce7-03d0cc185ff4.png)

with the help of the formula we can read the specific i-node block!! 

One of the most important decisions in the design of the inode is how
it refers to where data blocks are.

Now there is concept 
direct pointer : Inside inode there will be direct pointer(disk address). each pointer refers to the one disk block that belongs to file.


to support support for the bigger files file system designers intro the
In-direct ponters:  Instead of pointing to a block that
contains user data, it points to a block that contains more pointers, each
of which point to user data.

What is multilevel index 
direct pointer points to the data block 
indirect pointer it points to the pointers that contains pointers to point to the user data 
Double indirect pointer we have to add one more inode and in these block which will point to the indirect blocks.

You might be wondering: why use an imbalanced tree like this? Why
not a different approach? Well, as it turns out, many researchers have
studied file systems and how they are used, and virtually every time they
find certain “truths” that hold across the decades. One such finding is
that most files are small. This imbalanced design reflects such a reality; if
most files are indeed small, it makes sense to optimize for this case. Thus,
with a small number of direct pointers (12 is a typical number), an inode can directly point to 48 KB of data, needing one (or more) indirect blocks
for larger files


