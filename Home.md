![](https://github.com/FPGAwars/iceRegs/raw/main/wiki/Logo/iceReg-collection-github.png)

# Contents

* [Introduction](#introduction)  
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Quick Downloads](#quick-download)  
* [Registers](#registers)  
  * [System registers](#system-registers)  

# Introduction

In this collection you will find **Registers** and **Shift registers**. Use these blocks in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/)

TODO: Image

# Installation in Icestudio  

TODO

### Quick Download:

TODO

# Registers

The Registers store N-bits of information during a period of time. There are two main flavours: **System Registers** and **standard registers**, with or without **reset input**

![](https://github.com/FPGAwars/iceRegs/raw/main/wiki/images/regs-00.png)  

## System registers

The **system reg** (Sys-Reg) captures the N-bits input data on **every clock cycle**. Therefore, this is is a component that is all the time reading information, at the system clock frecuency (very fast)

(TODO)

## Draft

![](https://github.com/FPGAwars/iceFF/raw/main/wiki/images/dff-01.png)

The input data at a given **cycle n** is captured on the rising edge of the system clock and output at the **cycle n+1**. Its initial value, (the value at cycle 0) can be set as a parameter. Its default value is 0

This is the Truth table

| input (cycle n) | output (cycle n+1) | 
|-----------------|--------------------|
|  0              |    0               |
|  1              |    1               |

Because the System DFF captures data at cycle n and output it at cycle n+1, it its said that **it "Delays" the data 1 cycle**. That is the reason why it is call D Flip-Flip. The D means "Delay"

## TODO


-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
