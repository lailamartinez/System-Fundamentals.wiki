Week 04 - Journal 04

Storage Method Handout
	Continuous Allocation
		A type of storage method where a system assigns consecutive memory blocks to a process. One of the oldest memory allocation methods.

	Linked-List Allocation
		Each file is considered as a linked list of disk blocks. The disks blocks are distributed to a particular file that doesn’t need to be contiguous (sharing a common attribute/corner) on the disk. Each disk block is allocated to a file that contains a pointer which points to the next disk block to the same file.
			It can be unreliable, because if it’s missing a pointer, then it can lead to a loss of the remaining file.

	Segment-Based Allocation
		Uses a segment table to allocate multiple regions of contiguous blocks. The header of the file points to the table of the begin-block and end-block pairs.
		Segment-Based Allocation provided flexibility to break the allocation into various contiguous disk regions, while it reduces disk seek time.
		However, as the disk becomes more fragmented, in extreme cases, segment-based allocation needs a bigger table to locate piece-wise contiguous blocks. Additionally, random access are not as fast as the contiguous allocation, since the file system needs to locate the pair of begin block and end block that contains the target byte before making the disk accesses.

	Indexed Allocation
		Uses index to directly track the file block locations. The user defines the maximum file size, and the file allocates a file header with an array of pointers large enough to point to all file blocks.
		Although indexed allocation provides fast disk location lookups for random accesses, file block are possibly scattered all over the disk. Thus, the file system needs to provide an additional mechanisms to make sure disk blocks are grouped together well enough to ensure good performance.
		Note: As the file increases in size, the file system needs to reallocate the index array and copy old entries. Ideally, the index can grow incrementally.

	Multilevel Indexed Allocation
		Linux uses multilevel indexed allocation, meaning certain index entries point to INDEX blocks instead of DATA blocks.
		The multilevel index is optimized for both small and large files. Small files can be access through the first 12 pointers, while the large files can grow with incremental allocations of index blocks.
		Note: Accessing a data block under the triple indirect block needs multiple disk accesses. Additionally the number of pointers provided caps the largest file size.

	Inverted Allocation 
		Allocates a disk block by hashing the file block content to a disk location. With this, different file blocks that have the same content (ex. empty blocks) can share the same disk block for storage.
 
Secondary Storage Management Handout
	Introduction
		The computer’s main job is to execute programs. With these programs and the data they access, it must be in main memory during the execution of said programs. Ideally, we would like for the programs and it’s data to reside in memory permanently, but it is not possible for two reasons:
        * Main memory, in most cases, is too small to store all aspects of programs and data permanently.
        * Main memory is a volatile storage device that loses its contents when the power is turned off or lost.
		Thus, secondary storage is used to hold very large amounts of data permanently.

		Disk Structure
			Provides the bulk of secondary storage. Comes in multi-platter disk packs and have characteristics such as:
                * Each platter is divided into several tracks.
                * Each track has several sectors
                * Each platter has two surfaces
                * A cylinder is a set of tracks, which are at the same track position on all disk surfaces
                * The number of bytes/sector, tracks/plater and sectors/track varies among disk types
                * To access a sector, you must know the drive number, track/cylinder, surface and sector
                * A sector is the small data section that read or written on a block device

		Disk Performance Parameters
			The operating system takes charge of using the hardware efficiently, for disk drives, it means having fast access time and disk bandwidth.
			Disk Bandwidth - total number of bytes transferred, divided by the total time between the first request for service and completion of the lsat transfer. Access involves:
                * Read/write heads are moved to the correct track (seek time)
                * Electronically switched to the correct surface
                * Wait for the correct sector to rotate beneath the heads (latency time)
                * No seek time required when accessing tracks in the same cylinder

	Calculating Access Time
		Seek Time - Time taken to move the read/write head to required track/cylinder (includes start-up and settle-down times). Average seek times are 5 - 10ms (milliseconds)
		Latency Time - The time taken for the disk to spin around so that the required sector is under the head. 
			Hard Disks range from rotation speeds from 5,400 - 10,000+ rpm (10,000 rpm —> one rev. per 6ms). Average latency time is 3ms.
			Floppy disks range from 300 - 600 rpm. Average latency time is 100 - 200 ms.
		Transfer Time - Time taken to perform the data transfer between disk and main memory.

	Disk Space Management
		Disk have a set block size, the file system. Allocates disk space by the block. Allocating disk space by the block will always lead to some internal fragmentation. Generally, larger blocks result result in more fragmentation - smaller blocks, however means more disk work. Files have to be allocated disk space for storage. However, there are two concerns with that: 
            * Efficient utilization of disk space
            * Speed of access files

		Free Space List
			As files are deleted and created different areas of the disk are occupied or freed. The disk manager has to keep track of the free space list. There are three ways which the free space can be used:
			Bit Map or Bit Vector: Each disk block is represented by one bit. 1 = occupied, 0 = free. If blocks 2, 3, 4, & 5 were free, the bit vector would be: 11000011111…
				While bitmaps make finding contiguous blocks of free memory easy, it can be really big for a disk that is used normally today (4M bytes for a 16M byte disk). Also, searching a bitmap can be inefficient.
			Linked List: A pointer is kept to the first free block which points to the next free block, and so on. Once the pointer is pointed to the last free block it will point to NULL.
			Free Sequence List: Typically, free disk blocks are in contiguous pieces. Thus, the pointer only needs to be at the first free block of each sequence and record the number of blocks in the sequence. This can be used for any allocation method (but is particularly efficient for contiguous allocation) and it’s easily stored. Does lead to disk fragmentation.

	Disk Space Allocation Methods
		Each file is allocated contiguous disk blocks. For each file, the directory contains the location of its starting block and the number blocks. Access is simple. Sequential and direct access is possible. 
			Note: This allocation method reduces head movement during file access - most blocks are on the same cylinder.
		Finding space for a new file can be difficult. The free space list must be searched for a big enough chunk of contiguous space. At any time, a disk is made up of allocated and free sequences of blocks. Free block sequences are called holes. 
		The dynamic allocation issue: find the most suitable hole for a file of size n blocks. Three of the most used algorithms are:
            * First-Fit: Allocate the first hole that fits the file
            * Best-Fit: Allocate the smallest hole that fits the file
            * Worst-Fit: Allocate the biggest hole available
		All of these methods are prone to external fragmentation. Two solutions possible: Compaction or Abandon Contiguous Allocation.
		Contiguous Allocation also has problems: The size of the file must be known. However, most of the time the size is not known in advanced. Thus, as the file grows, it may have to be moved about the disk a lot in order to find a big enough space for its new size. Anticipating growth by over-allocating space leads to internal fragmentation, the extra space may never be used.

		Chained (Linked) Allocation
			The issues that are mentioned above are due to the need to allocate contiguous space. Linked allocation avoids those problems. This is achieved by allowing the disk space to be allocated randomly. A file’s space is a linked list of blocks. Pointers are maintained to the first and last blocks. Each blocks points to the next one. For each file, the device directory only contains the locations of its starting block.
			Access is difficult, only sequential access is available. To access a random block (any individual block within the file) the access must begin at the start and follow the pointers. Finding space for the files is easier, blocks are chosen from the free space list and linked to the previous blocks. There is no external fragmentation.
			Another issue is the space used by the pointers. With pointers all scattered in the disk, the possibility of losing a part of a file due to the corrupt pointer is really high. A partial solution to that is doubly linked lists. Another is storing file names and relative block numbers in each block (redundancy covers loss). But it requires more space.

		Indexed Allocation
			Solves the external fragmentation and file growth problems of contiguous allocation. However, it does have drawbacks. No direct access and scattered block pointers. All of the files’s block pointers are gathered together into its index block - an array of pointers to blocks stored on the disk (the ith entry is the pointer to the file’s ith block).
			Access is easy, both sequential and direct access is possible. No external fragmentation. Allocation is easy. Files are allocated extra blocks from the free space list as they grow.
		
		Disk Scheduling
			For a single disk: there will be a number I/O requests. If requests are selected at random, it will be the worst possible performance. There are multiple algorithms are out there to schedule the servicing of disk I/O requests.

		First Come First Serve (FCFS)
			I/O requests are served in the order in the which they reach.

		Shortest-Seek-Time-First (SSTF)
			Selects the request with the minimum seeks time for the current head position. 
				SCAN Scheduling - The disk arm starts at one end of the disk then moves towards the other end. Servicing requests until it gets to the other end of the disk where the head movement is reversed and servicing continues.

		Circular-Scan (C-Scan)
			The head moves from one end of the disk to the other, servicing as it goes. When it reaches the other end, it immediately returns to the beginning of the disk, without servicing any requests on the return trip.

		Circular-Look (C-Look)
			Arm only goes as far as the last request in each direction, then reverses direction immediately, without first going all the way to the end of the disk.

Complete CompTIA A+ Guide to Hardware and Software (7th Edition): Chapter 7: Storage Devices
	Storage Devices Overview
		Data devices hold the data we generate and want to keep: photos, PDFs, movies, Word Documents, spreadsheets and more. This data can be stored on optical media, flash media and magnetic media such as: hard drives.
		Data can also be stores ‘in the cloud’. Meaning that there are storage devices through the Internet to store data. Most Internet providers/ Mobile service providers offer limited storage over the cloud. It includes backing the data.
			‘In the cloud’ just refers to a lot of hard drives, servers and other devices in a remote location somewhere where your data is stored.

	Hard Drive Overview
		One of the most popular devices for storage: hard drives can be mounted inside the computer case or attached externally through a USB, IEEE 1394 (FireWire), eSATA or eSATAp port. Hard drives store more data than flash drives and move data faster than tape drives. It’s important to understand the technical aspects of a hard drive: knowing the part of the hard drive subsystem, how the operating system and the BIOS/UEFI work together with the drive and how to configure and troubleshoot a hard drive.
		Traditional mechanical hard drives are magnetic hard drives. They have multiple hard metal surfaces called platters. Each platter holds data on both sides and has two read/write heads, one for the top and bottom. The heads float and don’t touch the platter surface. Data is written using electromagnetism. The platter has magnetic particles that are affected by the read/write heads’s magnetic field, allowing 1’s and 0’s to be ‘placed’ or ‘induced’ onto the drive.
		Magnetic hard drives typically have two motors. One to turn the platters, one to move the read/write heads. The hard drive spins at different rotational rates called revolutions per minute (RPMs). The most common speeds are: 5400, 7200, 10000 and 15000 RPM. The faster the RPM in the drive, the faster the transfer rate.
		If the read/write head touches the platter, a head crash occurs (sometimes called HDI - head-to-disk interference), it can damage the platters or the head, causing the data to corrupt. Mean Time Between Failures(MTBF) is the average number of hours before a hard drive is likely to fail. These hards DO fail, so it’s important to back up data.
		Magnetic hard drives have concentric circles, each called tracks. Tracks are numbered starting from the outermost track (track 0 and so forth). The corresponding track on all surfaces is a cylinder.
			Ex. Cylinder 0 has all track 0s, cylinder 1 has all track 1s.
		Each track is separated to sectors with the circle divided into smaller bits. Typically each sector stores 512 bytes.

	Solid State Drive (SSD) Overview
		SSDs are storage devices that use nonvolatile flash memory tech instead of hard drive tech. They eliminate the #1 cause of hard drive failures: moving parts.
		SSDs use flash memory, therefore are low heat producing, reliable, quiet, secure, long-lasting and fast. They’re installed in laptops and desktops as internal and external units. They are also common in (some) mobile and tablet devices. Additionally, they are used in high-stakes environments (temperature extremes) or where the drive may be jolted. SSDs are used the most in these industries:
            * Medical - CRT/MRI image storage, monitoring equipment portable devices
            * IT - Video surveillance, wireless base stations, security appliances
            * Industrial - Robotic systems, test equipment, manufacturing devices
            * Automotive - Diagnostics, store safety information, store travel stats
		Another difference with SSDs is how the data is written. To write data, the SSD may have to do an erase operation, move data to another location and then write the information to memory. Regardless, performance is increased.
				Important Vocab:
                        - Write Amplification: minimum amount of memory storage space affected by a write request.
                        - Wear Leveling: a technique used to erase and write data using all of the memory blocks instead of the same memory blocks repeatedly.
		SSDs use a NAND structure: 1 bit = no data is stored at a location, 0 bit = presence of data. NAND Flash Memory retains data even when the device is powered off. 
		The main drawbacks SSDs is the cost. They are more expensive compared to hard drives and flash drives. Each memory block of an SSD has a finite number of reads and writes. As SSD writes data across the entire memory, capacity will last longer.

	Hard Drive Interfaces Overview
		A hard drive system must have a set number of rules to operate. These rules specify the number of heads on the drive, what commands the drive responds too, the cables used, the number of devices supported, number of data bits transferred at one time, etc. These rules make up a standard called: interface that manages communication with the hard drive. There are two major hard drive interfaces:
            * Integrated Drive Electronics (IDE) - AKA AT Attachment (ATA) or Enhanced IDE (EIDE): most common at home or office computers
            * Small Computer System Interface (SCSI): more commonly found in network servers
		
	Hard Drive Preparation Overview
		Once a drive is installed, configured and the hard drive type is entered in the Setup program, the drive must be prepared to accept data. There are two steps of hard drive preparation:
            * Partitioning: allows a drive letter to be assigned to one or more parts of the hard drive.
            * High-Level Formatting: prepares the drive for use of a particular file system. Allows drive to accept data from the operating system.
		Cluster: smallest part of spaces reserved for one file and is made up of specific number of sectors. Note: the number of hard drive sectors per track varies. The outer tracks hold more information (have more sectors) than the inner tracks. 

	Fault Tolerance
		A drive array is the use of two or more hard drives configured for speed, redundancy or both. Redundant Array of Independent Disks (RAID) allows for reading from and writing to multiple hard drives for larger storage areas, better performance and fault tolerance.
            - Fault Tolerance: The ability to continue functioning after a hard or software failure.
		A RAID array can be implemented with hardware or software. Hardware configures though the BIOS (Basic Input/Output System). Software RAID is configured through Windows or through software provided by the RAID adapter manufacturer. It can also be implemented with Flash Cache Modules (FCMs) and a traditional mechanical hard drive. 
		RAID comes in different levels: 0, 1, 0+1, 1+0 and 5. RAID drives are also hot swappable(can be removed or installed while power is applied to the computer). USB, SATA, and serial attached SCSI (SAS) all support hot swapping, but RAID is NOT required to be supported.

Guiding Questions
	Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain.
		I currently use cloud storage for my computer, tablet and phone. Additionally I use Google’s cloud for my school work. So far the cloud has worked very well for me and I have had no issues. It doesn’t make me worry about where my data is and I don’t constantly have to keep track of it.
	Have you encountered RAID in the past? Based on the resilience/performance tradeoffs, which level of RAID do you prefer?
		I have not encountered RAID in the past, but from the readings and class, I consider it reliable for most or all computer systems. I prefer level 5 RAID because it covered a lot of data and ensure my storage is able to be properly protected and salvageable if potentially lost.