# Introduction to Linux Tutorial

## Preparation

Prerequisite(s):
- Shell environment (WSL, Biocluster)

Objectives:
- Learn some background information about Linux
- Define some key terms about Linux and the command line interface (cli)
- Learn some basic command line functions

Commands covered in this session
- `pwd`, `cd`, `mkdir`, `ls`, `rm`, `mv`
- information about these commands can be accessed within a terminal by using 
```bash
man <command_name>
```
- official documentation at [manual-pages](https://www.kernel.org/doc/man-pages/)


---
## Introduction

### Quick history of Linux
<details>
    <summary>Click to expand</summary>
        
</details>


---
## Instruction

## `pwd` & `ls`
- **`pwd` - print name of current/working directory**
    - present working directory
    - try each of the following
```bash
pwd
PWD
```
- note that Linux is case sensitive
- **`ls` - list directory contents** 
    - this is a shortcut for `ll -s` (explore `ll` later)

## `cd`
- cd means change directory (aka folder)
- `/` is used in directory structure (Windows is `\`)
- `.` is your current dir, `..` will go to parent
- Try the following commands (use pwd to see where you are at any point)
```bash
cd /
pwd
cd home
cd ..
pwd
cd
cd ../..
pwd
cd etc
cd
cd etc
```


---
## Exercise 1
- find a system folder called "apt" using the commands from this session
- exploration only, do not modify anything

<details>
    <summary>Click here for the solution</summary>
        - cd /usr/lib/apt
</details>


---
## Discussion
- any errors?
- relative vs absolute paths
- '~' refers to /home/USERNAME/
- to find username use `whoami`

- use `clear` to clear your terminal