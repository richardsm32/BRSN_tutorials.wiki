# Introduction to Linux Tutorial

WIP Notes
- search EDIT inside the doc to highlight questions or comments. File issues with gitlab to discuss them.

EDIT 
    - is it excessive to number each subsection?
    - need to include navigation (using tab, up arrow)
    - also include copy/paste
    - other simple commands? cal, date
    - include exit at end of tutorial



# 1. Overview

1.1 Prerequisite(s):
- Shell environment (WSL, Biocluster)

1.2 Objectives:
- Learn some background information about Linux
- Define some key terms about Linux and the command line interface (CLI)
- Learn some basic command line functions

1.3 Commands covered in this session
- `pwd`, `cd`, `mkdir`, `ls`, `rm`, `mv`
- information about these commands can be accessed within a terminal by using 
```bash
man <command_name>
```
- a shorter summary can be found by using 
```bash
<command_name> --help
```
- official documentation at [manual-pages](https://www.kernel.org/doc/man-pages/)

1.4 Questions?

---
# 2. Introduction

## 2.1 Quick history of Linux
<details>
    <summary>Click to expand</summary>
        <p>Linux comes from an early operating system called Unix. Users would connect to multi-user mainframe computers by display and keyboard only. Text is very light-weight compared to graphic user interfaces (GUI). Interacting with an operating system above the computer components was a "shell".</p>
        <img src="https://cdn-media-1.freecodecamp.org/images/8dQXHBemVAUp4xgVzFqgEHGyNjCsQT0usHBw" alt = "Shell Diagram" style="width:160px;height:100px;"/>
        <p>Users interacted with the system by sending input and receiving output. They used programs or commands in the  programming language - initially sh, now bash. Thus the command line has been the basis of Linux systems ever since. It can be confusing to learn but offers the best performance, can be automated with scripts, and many important scientific tools use cli for development.</p>  
        <br />
</details>

Questions?

---
## 2.2 Definitions

EDIT - should this be collapsed??

NOTE: some organizations use terms more specifically, these are the general definitions

- command line interface
    - text session where the user enters commands with optional arguments. Output is displayed from the operating system (OS).
- shell
    - a text-mode application containing a CLI to the OS
    - note that in casual usage, shell, prompt, terminal, and console all refer to the same thing
- console application
    - a command line program that functions without a required graphical interface
- bash
    - commonly distributed shell, or command language interpreter for Linux
    - an enhanced version of the original, called sh
- Ubuntu
    - a popular Linux distribution (distro) based on Debian (another distro)
    - widely used and considered to be very user friendly
- terminal
    - used synonymously with shell
    - can also refer to the physical hardware used to interface with the OS
- prompt
    - short for command prompt, refers to the small section preceeding a command
    - in bash this has:
        - user
        - name of the computer
        - current directory (folder)
        - usually ends with $
- GUI (pronounced Gooey)
    - graphical user interface 


2.3 Questions??

<br />

---
# 3.0 Instruction

In a Ubuntu desktop environment, you can use the "Terminal" application for the CLI. Alternatively you can use **Ctrl-Alt-T**. 

If you are in Ubuntu is WSL or the Biocluster, you're already using CLI.

## 3.1 `pwd` & `ls`
- **`pwd` - print name of current/working directory**
    - print working directory
    - try each of the following
```bash
pwd
PWD
```
- note that Linux is case sensitive

- **`ls` - list directory contents** 
    - this is a shortcut for `ll -s` (explore `ll` later)
    - the `-s` is a command line argument
    - these arguments give flexibility and options to commands

```bash
pwd --help
pwd -h
```
- `-h` is often a shortcut for `--help` but can also have a meaning as an argument, use caution

## 3.2 `cd`
- `cd` means change directory (aka folder)
- `/` is used in directory structure (Windows is `\`)
- `.` is your current dir (a single dot character) 
- `..` will go to parent (two dots)
- mini-exercise 
    - view the command line arguments for `cd`
    <details>
    <summary>Click here for the solution</summary>
        cd --help
</details>

- `/` is a critical directory in Linux systems, it is the root directory
    - all other storage branches from this location, even other drives (in /mnt)


<br />

---
## 3.3 Exercise 1
- Try the following commands (use pwd to see where you are at any point, or look at the promp)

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

- note that using paths like `home` or `etc` only works if they are a subdirectory of your current directory, otherwise a full or absolute path must be used

## 3.4 Challenge
- find a system folder called "apt" using the commands from this session
- exploration only, do not modify anything

<details>
    <summary>Click here for the solution</summary>
        - cd /usr/lib/apt
</details>
<br/>

--- 
## 3.5 Discussion
- any errors?
- relative vs absolute paths
- '~' refers to /home/USERNAME/
- to find username use `whoami`

- use `clear` to clear your terminal

