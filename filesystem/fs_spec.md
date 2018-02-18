# 3. File System: Specification

## Table of Contents

* [3\. File System: Specification](#3-file-system-specification)
  * [1\. Overview](#1-overview)
    * [1\-1\. File System](#1-1-file-system)
    * [1\-2\. File](#1-2-file)
    * [1\-3\. Inode](#1-3-inode)
  * [2\. Implementation Specification](#2-implementation-specification)
    * [2\-1\. Expand the maximum size of a file](#2-1-expand-the-maximum-size-of-a-file)
    * [2\-2\. Test Program](#2-2-test-program)
    * [2\-3\. Tips](#2-3-tips)

## [1. Overview](#table-of-contents)

### [1-1. File System](#table-of-contents)

A file system provides an efficient and convenient access to the permanent storage device by allowing data to be stored, located, and retrieved easily. Two main roles of file system are how the file system should look to the user and creating algorithms and data structures to map the logical file system onto the physical-storage secondary devices.

### [1-2. File](#table-of-contents)

Computers can store information on various storage media, such as hard disk drives, solid state drives, etc. So that the computer system will be convenient to use, the op- erating system provides a uniform logical view of information storage. **The operating system abstracts from the physical properties of its storage devices to define a log- ical storage unit, the *file*.** Files are mapped by the operating system onto physical devices. These storage devices are usually nonvolatile, so the contents are persistent through power failures and system reboots.

A file is a named collection of related information that is recorded on secondary stor- age. From a user’s perspective, a file is the smallest allotment of **logical** secondary storage; that is, data cannot be written to secondary storage unless they are within a file. Commonly, files represent programs(both source and object forms) and data. Data files may be numeric, alphabetic, alphanumeric, or binary. Files may be free form, such as text files, or may be formatted rigidly. In general, a file is a sequence of bits, bytes, lines, or records, the meaning of which is defined by the file’s creator and user. The concept of a file is thus extremely general.

### [1-3. Inode](#table-of-contents)

A file system relies on data structures about the files, beside the file content. The former are called metadata(data that describe data). Each file is associated with an inode, which is identified by an integer number, often referred to as an i-number or inode number. Each inode stores the attributes and disk block location(s) of the file’s data.

The inode number indexes a table of inodes in a known location on the device. From the inode number, the kernel’s file system driver can access the inode contents, in- cluding the location of the file - thus allowing access to the file.

## [2. Implementation Specification](#table-of-contents)

### [2-1. Expand the maximum size of a file](#table-of-contents)

The goal of this project is to expand the maximum size a file can have. As you go through the project, you will learn more about how xv6 is building the its file system. The structure of the inode that xv6 currently has is shown below. Refer the figure and Implement a double indirect block to increase the capacity of the file.

<img src="https://github.com/hrzon/Class_OperatingSystems_xv6/blob/master/img/fs_spec.png" alt="diagram" width="549">

### [2-2. Test Program](#table-of-contents)

The test program for this project is very simple.

Note that you need to build a test program by adding it to the Makefile.

- Create test: write 512 * 1024 = 512 Kbytes file
- Read test: read the generated file and verify the data writte correctly.
- Stress test: Create and Remove the file 20 times.
  The total writing size is 512 * 1024 * 20 = 10 Mbytes.

### [2-3. Tips](#table-of-contents)

- struct inode // file.h
- struct dinode // fs.h
- \#define FSSIZE 2000 // param.h
- some defined constants // fs.h
- static uint bmap(struct inode *ip, uint bn) // fs.c
- static void itrunc(struct inode *ip) // fs.c