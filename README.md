# EMU8086 Lab Studio

A Windows editor, assembler and debugger for university assembly labs.

[![EMU8086 Lab Studio front page](images/cover.webp)](https://harris-py.github.io/projects/emu8086-lab-studio.html)

**[See it on my website](https://harris-py.github.io/projects/emu8086-lab-studio.html)**

![The editor and debugger paused on the same line of a 32-bit program](images/emu-hero.webp)

*The editor and debugger paused on the same line of a 32-bit program*

## Why I built it

Assembly labs used to run in a 16-bit emulator, and moving to 32-bit meant setup code that confused beginners. Lab Studio keeps the familiar emulator windows and lets students write 32-bit programs in a short form.

## What it does

- Runs old 16-bit lab programs unchanged.
- Steps forward and back, and shows registers, memory and machine code at every step.
- Accepts a short form that needs no include lines or main procedure.
- Points to the student's own line when the code has an error.

## Built with

Rust, Win32, x86 Assembly

## More pictures

![Design mockup of the next version, not released yet](images/emu-next.webp)

*Design mockup of the next version, not released yet*

## Source code

The source is private because it includes worked answers to current labs.

This repository holds only the description and pictures. For questions, email m.haris2124@gmail.com.
