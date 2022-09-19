Memory Overview:

RAM (random-access memory): A volatile type of memory that loses its data when power to the computer is shut off.

DRAM (dynamic random-access memory): One of two major RAM types that is less expensive but also slower than SRAM. DRAM requires periodic refreshing of the electrical charges holding the 1s and 0s.

SRAM (static random-access memory) Memory that is faster but more expensive than DRAM. SRAM is also known as cache memory, or L2 cache.

refresh (process): A rewrite of the information inside memory chips.

cache memory: Fast memory designed to increase processor operations.

The RAM is divided into two types, DRAM and SRAM, where the DRAM is less expensive but slower than the SRAM due to refreshes that rewrite the binary while other processes happen. “Most memory is found in the DRAM” and other places in which data is located in are cache or the harddrive.

I never learned about the different types of RAM so this section was very interesting for me. Especially learning about RAM and ROM since I had heard of ROM before.

![06fig01](https://user-images.githubusercontent.com/112430968/191135532-47a750fb-2b2c-4809-af56-fa9bc105a8db.jpg)

Planning A Memory Installation 
Memory Module Types

heat spreader: Aluminum or copper fittings on memory modules used to dissipate heat.

DDR2 (double data rate 2) An upgrade to the DDR SDRAM standard and sometimes is called DDR2 RAM. It includes the following modules: DDR2-400, DDR2-533, DDR2-667, DDR2-800, and DDR2-1000. DDR2 uses 240-pin DIMMs and is not compatible with DDR; however, the higher-end (faster) DDR2 modules are backward compatible with the slower DDR2 modules.

DDR3 (double data rate 3) An upgrade from DDR2 for speeds up to 1600MHz that better supports dual-core and quad-core processor-based systems.

DDR4 Operates at a lower voltage and faster speeds than DDR3 and lower modules.

Chipsets control the local bus, memory, DMA, interrupts, and cache memory which helps determine if the motherboard can support better memory chips. 

![06tab01](https://user-images.githubusercontent.com/112430968/191135676-9fd7766e-96cb-446b-b2f1-7d222388881b.jpg)

Memory Features

parity: A method of checking data accuracy.

nonparity: A less expensive type of memory chip but does not perform error checking.

ECC (error correcting code): Uses a mathematical algorithm to verify data accuracy. ECC is more expensive than parity, and the motherboard or memory controllers must also have additional circuitry to process ECC.
SPD (serial presence detect): An extra EEPROM feature that allows the system BIOS to read the EEPROM (which contains memory information such as capacity, voltage, error detection, refresh rates, and data width) and adjusts motherboard timings for best CPU to RAM performance.

non-ECC: A type of memory that does not do error correction. Most workstation memory is non-ECC memory.

unbuffered memory Memory that does not delay all data transfers by one clock tick to ensure accuracy as registered memory does. Used in low- to medium-powered computers.

Parity is a bit confusing??
It turns on and off based on the number of 1s in the binary???
Yet other devices can support certain other categories such as ECC, nonparity, etc. 

![06tab03](https://user-images.githubusercontent.com/112430968/191135700-01b43b2f-33fd-4e36-ad40-bcd371897d0d.jpg)

Windows Disk Caching

virtual memory: A method of simulating extra memory by using the hard disk space as if it were RAM.

swap file: A temporary file in hard disk space used by Windows that varies in size depending on the amount of RAM installed, available hard drive space, and the amount of memory needed to run the application.

page: In Windows disk caching, a 4KB block of memory space. The operating system swaps or pages the application to and from the temporary swap file as needed if RAM is not large enough to handle the application.

PAE (physical address extension): A feature provided by Intel that allows up to 64GB of physical memory to be used for motherboards that support it.

Virtual memory helps devices run larger applications and manage other applications when activated at the same time.  Every applicationhas its own space in the memory and  “the Memory Pager maps the virtual memory addresses from the individual processes’ address space to physical pages in the computer’s memory chips” (textbook).

It was bit confusing but it’s understandable with how the RAM and Harddrive can only hold so much.  I just couldn’t follow some of the examples shown.

![06fig16](https://user-images.githubusercontent.com/112430968/191135771-a02fa59f-b562-424f-b1a9-0ee9be1aed26.jpg)

Monitoring Memory Usage In Windows

Performance utility: A utility that monitors memory and other hardware parameters usage aspects.

Task manager can see memory usage and graphs the usage of the CPU.

I am already familiar with task manager as I use it to get rid of unwanted programs when my computer starts getting slower. For people who don’t know about task manager, I believe people need to learn about it as it’s very useful to know hwoto clear up your computer processes. 

![06tab08](https://user-images.githubusercontent.com/112430968/191135813-12db57fb-a63a-4c22-bd2e-c089265fb28d.jpg)
![06tab09](https://user-images.githubusercontent.com/112430968/191135818-b3343bfe-f5a5-49ed-93dc-84231a657462.jpg)

Flash Memory

flash memory: A type of nonvolatile memory that holds data when the power is off.

USB flash drive: Sometimes called a flash drive or a memory stick, a drive that allows storage via a USB port.

The purpose of flash memory is to store the operating system and instructions while the computer is powered off, while also storing extra storage such as photos, videos, etc with flash drives. 

Flash drives are still used frequently and should be known how they work to understand how to use them. By knoewing about flash memory and drives, we know how they work and help us. This section was very helpful, yet I’ve used flash drives before so I know how to use them, making this section feel repetitive to me. 
