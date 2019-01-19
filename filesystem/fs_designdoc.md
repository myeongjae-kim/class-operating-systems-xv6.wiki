# 3. File System: Expanding the maximum size of a file.

## Table of Contents

1. [Requirements](#3-1-requirements)
2. [Design](#3-2-design)
   1. [Debugging flag](#3-2-1-debugging-flag)
   2. [Idea](#3-2-2-idea)
   3. [Implementations](#3-2-3-implementations)
   4. [Problmes and Solutions](#3-2-4-problems-and-solutions)

## [3-1. Requirements](#table-of-contents)

- Adding double indirect pointers to the inode for expanding a maximum file size.

## [3-2. Design](#table-of-contents)

### [3-2-1. Debugging flag](#table-of-contents)

\#define FS_DEBUGGING  is in 'param.h'. If it is defined, debugging messages are printed.

### [3-2-2. Idea](#table-of-contents)

The test program calls write(), read(), unlink(). I have followed function calls, and there are codes that modifying 'inode'. Below are the codes that needed to be changed to implement double indirect pointers.

- **write(), read()**

  <img src="https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/img/fs_read_write.png" alt = "read_write" width="700">

```
bmap(){
  /* 'bn' means 'block number' */
  if(bn < NDIRECT) { 
    /* when block number is one of direct pointers */
  }
  if(bn < NINDIRECT) {
    /* when block number is one of indirect pointers */
  }
  
  /* below codes will be added for implementing Double indirect pointers */
  if(bn < NDBINDIRECT) {
    /* when block number is one of double indirect pointers */
  }
}
```

- **unlink()**


<img src="https://github.com/myeongjae-kim/class-operating-systems-xv6/blob/master/img/fs_unlink.png" alt = "unlink" width="700">

```
itrunc(){
  /* it calls bfree() about all pointers to delete data */
  for(every direct pointer) {
    bfree();
  }
  if(indirect pointer is not NULL) {
    /* call bread() to get direct pointers in array at which the indirect pointer is pointing */
    bread(); 
    for(every direct pointer in the array) {
      bfree();
    }
  }
  
  /* below codes will be added for implementing Double indirect pointers */
  if(double indirect pointer is not NULL) {
    /* call bread() to get indirect pointers in array at which the double indirect pointer is pointing */
    bread(); 
    for(every indirect pointer in the array) {
      if(indirect pointer is not NULL) {
        /* call bread() to get direct pointers in array at which the indirect pointer is pointing */
        bread(); 
        for(every direct pointer in the array) {
          bfree();
        }
      }
    }
  }
}
```

### [3-2-3. Implementations](#table-of-contents)

**file.h**

I added one more element to 'addrs' in 'struct inode'. The added element will be a double indirect pointer.

**fs.h**

I added one more element to 'addrs' in 'struct dinode'. The added element will be a double indirect pointer.

'NDIRECT' should be decreased by one because double indirect pointer is added. The size of the structure should not be changed. It is perfectly fit at a block of disk. The size of 'struct dinode' should be multiple of BSIZE. This is checked in 84th line of 'mkfs.c'.

'NDBINDIRECT' is added. It is the number of elements in an array that the double indirect pointer is pointing.

**fs.c**

I added codes to 'bmap()' and 'itrunc()'. These codes are controlling double indirect pointer when they are needed. Writing these codes is felt to me like wrapping the original codes. What I did is just adding a layer for double indirection.

### [3-2-4. Problems and Solutions](#table-of-contents)

**problem: panic("incorrect blockno") is called in idestart() in ide.c**

The test program's iteration number is 1024. When the number is below 101, the test is executed well, but when the number is 273, the problem is occurred.

The cause was that I made a mistake at counting the number of elements in an array that is pointed by double indirect pointer. The number of 'NINDIRECT' is 128, and 'NDBINDIRECT' is 128 * 128 because there is one more depth than an array pointed by indirect pointer.

I fixed my codes which is added in bmap() and itrunc(). Specifically, writing codes in 'for' loop in itrunc() was quite confusing.

