---
layout: project
title: Simple modular bit adder
description: Component of simple calculator 
technologies:
  - N/A

featured: false   # change to true to always show this project on your home page
image: /assets/images/bitadderProjectThumbnail.png

imagealt: A side view of the modular adder unit

---
!!This page still under construction!!

This is a part of a bigger ongoing project, building a working cpu in game. We choose minecraft as our platform since it is quite accessible and has a lot of logic operaetors we can utilize.

Here is how we solved the problem - we decided to start with building an adder, which is done by replicating the logic circuit below in game:
 
![Logic circuit for the modular bit adder]({{ '/assets/images/bitadder.png' | relative_url }}) 

Then, by connecting the carry out to another full adder's carry in. We successfully carried a bit over. Their sum can be displayed or carried furthur.

[See the 3D schematic of a 5bit adder](https://www.shulkr.com/en/schematics/ajgdNIHQ8W1i/5bitadder-2binaryinput-v1-0)