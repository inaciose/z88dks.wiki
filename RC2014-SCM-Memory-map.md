# SCM Memory Map

The Small Computer Monitor’s code can be assembled to almost anywhere in memory and so can its workspace (in RAM). However, there are some locations in the bottom of memory which have fixed uses and can not be moved.

The standard build places the monitor code starting at $0000 and currently extends to nearly 8 kbytes. Workspace and stack is at the very top of memory from about $FC00 to $FFFF.

The fixed locations at the bottom of memory are determined by the Z80’s special features, namely hardware reset, restart instructions and interrupt service. These addresses can fall within the monitor ROM or be in RAM.

These locations are:

* $0000 Restart 00, monitor cold start (CP/M 2 warm boot)
* $0003 Monitor warm start (CP/M 2, IOBYTE, drive/user)
* $0005 Reserved for monitor FDOS (CP/M 2, FDOS entry point)
* $0008 Restart 08, console character output
* $0010 Restart 10, console character input
* $0018 Restart 18, console input status
* $0020 Restart 20, not currently used
* $0028 Restart 28, use for debugging breakpoint
* $0030 Restart 30, API entry point
* $0038 Restart 38, interrupt mode 1 handler
* $0040 ROM customisation: Initial console device ($01 to $06)
* $0041 ROM customisation: Initial baud rate for console device 1
* $0042 ROM customisation: Initial baud rate for console device 2
* $0043 Not currently used, to $0065
* $005C Not currently used, to $0065 (CP/M 2, default FCB, to $007F)
* $0066 NMI interrupt handler (CP/M 2 default FCB)
* $0080 Monitor code area (CP/M 2, DMA buffer to $00FF)

If the monitor code is assembled to the bottom of memory, these special locations are included in the monitor code and are thus set up as required. 

If the monitor is assembled elsewhere in memory these locations must be in RAM and are written to during initialisation to establish the required contents.

# API function $28, get top of free memory
Parameters: none

Returns: DE = Highest location not in use by the Monitor

# API function $29, set top of free memory
Parameters: DE = Highest location not in use by the Monitor

Returns: none

These functions enable the top of free memory to be determined and also to be changed.

The top of free memory is the highest location in RAM which is not being used by the Monitor. Typically this will be $FBFF.

Any software that requires some private memory can lower this location with the “set top of free memory” API, thus claiming some space. A device driver may wish to do this.