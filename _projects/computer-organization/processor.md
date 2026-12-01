---
title: "Project: Processor"
layout: markdown
---

# Project: Processor

## Objective(s)
* Build a 9-bit processor
* Understand and use: multiplexor(s), decoder(s), register-file(s), ALU(s), adder(s), flip-flop(s), RAM, and basic gate(s)

## Overview
* You will take the digital logic we learned in class to build a simple processor
	* 4 x 9-bit registers
	* 1 x 9-bit PC register
	* 8 Instructions
	* Single instruction format
	* Memory:
		* Data: 0x000 - 0x0FF 
		* Text: 0x100 - 0x1FF (PC starts at 0x100)
	* Use a Button in CircuitVerse (or something similar) to launch fetch-decode-execute

## Instruction Set
* Format:

|      |      |      |      |
|:----:|:----:|:----:|:----:|
|opcode|  dr  |  lr  |  rr  |
|3-bits|2-bits|2-bits|2-bits|

* and   dr lr rr - opcode: 000
	* $$dr = lr \& rr$$
* or    dr lr rr - opcode: 001
	* $$dr = lr | rr$$
* add   dr lr rr - opcode: 010
	* $$dr = lr + rr$$
* sub   dr lr rr - opcode: 110
	* $$dr = lr - rr$$
* jump  dr lr rr - opcode: 011
	* $$PC = dr$$, lr and rr are ignored
* nop   dr lr rr - opcode: 100
	* dl, lr, and rr are ignored
* nop   dr lr rr - opcode: 101
	* dl, lr, and rr are ignored
* nop   dr lr rr - opcode: 111
	* dl, lr, and rr are ignored

## Exercise Requirements
* Copy this to start: 

<iframe src="https://circuitverse.org/users/479923/projects/project-start-e3cb0c51-f26a-413b-8d5b-24050c1c603b/simulator/embed?theme=color-blind&display_title=false&clock_time=false&fullscreen=true&zoom_in_out=true" style="border-width:2px; border-style: solid; border-color:;" name="myiframe" id="projectPreview" scrolling="no" frameborder="1" marginheight="0px" marginwidth="0px" height="500" width="500" allowFullScreen></iframe>

* Fill in the rest of the logic so that the above functionality is provided. Note, registry file will not be have any non-zero values.

## Submission Requirements
* Upload to Canvas the link to your solution.

## Grading Criteria
* You have used [good commit messages](https://cbea.ms/git-commit/)
* You have committed incrementally
* You have committed and pushed the completed exercise
* Followed the class [coding standards](https://mdecker.net/standards/coding-standards.html)
* You have designed a working processor as described above
