
# Week 5
## Reading Notes


Design Overview
Important development triangle. 
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/12fig01.jpg)


Computer System Design

Computer-aided design (CAD) and computer-aided manufacturing (CAM)


Motherboard and Associated Component Design

A motherboard, chipset, and CPU all directly interact or need one another. Motherboards that have the Intel Haswell chipset, can often have up to six USB 3.0 ports, a built-in GPU, and or a PCIe v3.0 video card expansion slot for example. Most technicians choose a motherboard by specific chipset.  Sure specific actions have specific issues, but a user might still require high-end video and or USB ports.

When selecting processors, it is important to consider what nanotechnology is used. Processor technology is measured in nanometers. Processors and chipsets that measure 14-nm or 22-nm technology often hold more transistors in the same space as processors/chipsets that measure 32-nm or 45-nm. Traditionally, the smaller the technology, the lower the heat produced.

Storage Subsystem Design

Table 12.2 helps with the storage device options
![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/12tab02.jpg)

Troubleshooting Overview

Step 1. Identify the problem.

Step 2. Establish a theory of probable cause (question the obvious and hidden).

Step 3. Test the theory to determine the cause.

Step 4. Establish a plan of action to resolve the problem and implement the solution.

Step 5. Verify full system functionality and, if applicable, implement preventive measures.

Step 6. Document findings, actions, and outcomes.

# Week 6
## Reading Questions

Do you think you would find it useful when doing your day-to-day computing tasks? Why or why not?
 I've used event viewer so many times when trying to diagnose why my computer chocked and hiccuped doing anything.

Have you ever had to use the Recovery Console to boot your computer? If so, discuss your experience with the tool: Was it easy to use? Were you able to solve the problem?
What is the usefulness of a tool like Windows Task Manager? Have you ever used this tool in the past, and for what purposes?

I've used the recovery console to check through launch settings on a computer in the past.  Using this tool is normally painful starting at just the fact that it doesn't have a GUI.

## Handouts Notes

N/A nothing new to note.

## Reading notes

The Microsoft Management Console is a utility program that is embedded in Windows OS.
You can start the Microsoft Management console and open a saved console using the mmc path\filename.msc command.


The Services and Applications section can contain a frequently used option is services. Service applications can be accessed through the window or configured so that it starts when the computer boots. Clicking on the Services option opens a list of services installed on the computer displays in the right window. 
Overview of the Windows Boot Process

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/16tab16.jpg)

The system volume is the partition on a drive needed just for an OS. The boot volume where the OS is held.  Whether it is a partition or Logical drive. Sometimes the system volume and the boot volume can be on the same partition.  Sometimes a system can struggle to boot so you might have to take a different path below are some options.

![](https://learning.oreilly.com/api/v2/epubs/urn:orm:book:9780134393193/files/graphics/16tab19.jpg)


System Configuration Utility
The System Configuration config command is used to troubleshoot Windows startup problems by disabling startup programs and services one at a time or several at once. This graphical utility reduces the chances of making typing errors, deleting files, and other misfortunes that occur when technicians work from a command prompt

Task Manager

[Task Manager](https://learning.oreilly.com/library/view/complete-comptia-a/9780134393193/gloss01.html#gloss01_1248) is a Windows-based utility that displays applications currently loaded into memory, processes that are currently running, processor usage, and memory details. To activate Task Manager, right-click or tap and briefly hold an empty spot on the taskbar and select Task Manager. Task Manager is commonly used to kill (stop) programs that have quit responding. Task Manager is also a great way to get a graphical overview of how the system performs or which programs use a lot of memory.

# Week 7

## Text Book Reading Notes
### Basic Operating Systems Overview

Operating systems (OS) ties together software to hardware and system to user. An operating system can just be a command line.  More often than not it is a combo of a functional Graphic User Interface and a command line.  To have deeper access to the functions of an OS, technicians often use what ever a command prompt application or terminal to use commands.  

![15fig02](https://user-images.githubusercontent.com/112409237/197356539-84903683-1ca2-4a95-911b-e99d92348746.jpg)

### Managing Windows Files and Folders

Below are some extension types.

![extensions](https://user-images.githubusercontent.com/112409237/197357405-3ef38f10-39cf-41d8-bb78-0f19ee461513.png)

Indexing is a process that Windows uses to quickly search and access easily. 

## Article Notes

PowerShell is a great tool for interacting with a Windows OS on a deeper level.  Where commonly recognized commands stop PowerShell continues.  Generating complicated functional scripts goes to PowerShell.  You can interact with all forms of data in PowerShell. 

# Week 8

## Website Notes

Serial transmission, is a data communication system where bits flow between each system bi-directional. A bit flows per clock pulse.

Parallel Transmission, is a data communication system where data flows simultaneously allowing for more to be transmitted between systems. 

When an external device interacts with a system the data from the interaction is stored on the system's memory unit. 
