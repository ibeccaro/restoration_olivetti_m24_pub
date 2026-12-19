# Olivetti M24 restoration

![M24](img/m24.jpeg)
A friend came with this untested M24 he wanted to restore.

The machine was not powered on since years so before the the first poweron attempt at least a deep cleaning was needed.

At the first poweron attempt (AFAIK its X2 caps are not as dangerous as RIFA and no, i did not test the PSU output first!) the machine gave no signs of life, no fans, nothing, so the hope was for a bad power supply, and actually it was.
 
By replacing the psu with a known working one the M24 powered on regularilly (these machines are quite mules) with the hard disk spinning but not being detected and the monitor flickering vertically and some missed keystrokes.

## Dissassembly
Disassembling the M24 was as always easy, two screws on the back of the CPU for the upper cover and two others for the lower one. By removeing the upper cover you get access to the video card, the bus converter board with custom olivetti slots extension to 8 bit isa, the mfm hard disk controller, the PSU and the drives castle.

![upper internals](img/upper_internals0.jpeg)
![upper internals video card](img/upper_internals2_video_card.jpeg)

the video card is the classic GO380 with its db25 output and its Motorola 6845 crt controller (Documentation included from the quick service guide)

![upper internals video card](img/upper_internals2_video_card2.jpeg)
![upper internals video card](img/video_card_go380.svg)

The PSU is the canonical Alitec LA16 220VAC, with its particular connections

![Upper internals PSU connections](img/upper_internals3_psu_conn.jpeg)

The drive castle consists of the miniscribe mfm hard disk, and a 5,25 floppy disk drive both of wich i did not take notice of the model, sadly.

![Upper internals Drive castle and conn](img/upper_internals_drive_castle1.jpeg)
![Upper internals Drive castle and conn](img/upper_internals_drive_castle2.jpeg)
![Upper internals Drive castle miniscribe hdd](img/upper_internals_drive_castle_hdd_miniscribe.jpeg)


## MFM Hard Disk restoration "The M24 Curse"
The controller was an ST506 Olivetti GO391 and the hard disk a miniscribe 5,25" half size unit, possibly a Miniscribe 3425 as from working configuration (documentation is present in this repository)
. 

![Go391](img/mfm_hdd_controller_go391_1.jpeg)
![Go391](img/mfm_hdd_controller_go391_2a.jpeg)

The first intervention was to make the hard disk work again, and it came out both mainboard dip switches and controller jumpers was pseudo randomly configured, in particular non-existant controller bios was enabled and headscurrent settings was wrong. 

Now the POST detected 1 hard disk present but is still not booting.


Booting from the customer disk (image prensent in this repo) the diagnostic started regularilly but the hard disk was still not detected nor working (LLF luckilly failed).

I removed the disk cables to make some mechanical intervention on the disk itself (a bit of oil on stepper motor and so) and reconnecting it i noticed the labels indicating the upper and lower sides of the controller connection were misplaced, the control cable was connected upside down. 

Reconnecting it in the correct way made the hard disk start regularilly with the machine booting from it to MS-DOS 2.11 prompt, with its old content still available and ready to be backed up.

![MS-DOS 2,11](img/screen_msdos211.jpeg)

I call this odd situations, presenting regularilly on every M24 i encountered, **"the M24 curse"**: NO WAY you'll find one with the controller jumpers configured correctly and this one in particular had the mainboard dip switches configured badly and the control flat cable reversed also.


## Monitor Restoration
I actualy never opened an M24 monitor (a monochrome Hantarex MDU1231 from Florence rebranded int this case) , so i have to thank Antonio Busi, a former olivetti technician, for pointing me immediatly in the right direction for the trimmers to touch.

![Monitor internals](img/monitor_internals1.jpeg)
![Monitor internals](img/monitor_internals1.jpeg)

After opening the monitor and locating, thanks to the service manual also, the correct trimmers to alter, on the first attempt the monitor came back to correct operations.

below i'm listing trimmers available according to monitor manual, in this case the trimmers i touched were RV2, RV3 and RV4

| Trimmer | Function | Value |
|---------|---------------------------------|--------|
| RV1 |	+12 V adjustment	| 470 Ω |
| RV2	| Vertical size	| 1 MΩ |
| RV3	| Vertical hold	| 1 MΩ |
| RV4	| hold (60 Hz) |	100 kΩ |
| RV5	| size (60 Hz) |	220 kΩ |
| RV6	| Vertical linearity	 | 100 kΩ |
| RV7	| Intensity	| 10 kΩ |
| RV8	| Brightness |	10 kΩ |
| RV9	| Horizontal frequency |	100 kΩ |
| RV10	| Horizontal phase |	47 kΩ |
| RV11	| Screen / G1 adjustment |	1 MΩ |
| RV12	| Focus	| 4.7 MΩ |



## MFM Hard disk content preservation
My friend asked if it was possible to preserve the hard disk content to give it back to the previous M24 owner.

Sadly i do not possess an MFM emulator like this one [MFM Hard Disk Reader/Emulator](https://www.pdp8online.com/mfm/) able to take images of the disk, nor and appropriate linux (or other os) box active to use the isa 8 bit controller directly. So i proceeded to connect a laptop linux box with serial RS232 a null modem cable and transferred the data on the disk with Telix 2 on m24 to minicom on linux.
The direct transfer gave often errors so i proceeded files with pkzip to compress every single directory (including root) and transferring the zip files

the softwares used and the hard disk content are present in this repository


## Software reinstall to obtain a "clean" machine
After backing up content i proceeded to "clean" it and resinstalling software from scratch.
I chosed to install and AT&T 6300 MS DOS 3.30, since it is the US market version of M24 and i already have a complete set of diskettes ready.



```
   ____      ____..--'   ____      ____..--'    .-''-.    .---.     
 .'  __ `.  |        | .'  __ `.  |        |  .'_ _   \   | ,_|     
/   '  \  \ |   .-'  '/   '  \  \ |   .-'  ' / ( ` )   ',-./  )     
|___|  /  | |.-'.'   /|___|  /  | |.-'.'   /. (_ o _)  |\  '_ '`)   
   _.-`   |    /   _/    _.-`   |    /   _/ |  (_,_)___| > (_)  )   
.'   _    |  .'._( )_ .'   _    |  .'._( )_ '  \   .---.(  .  .-'   
|  _( )_  |.'  (_'o._)|  _( )_  |.'  (_'o._) \  `-'    / `-'`-'|___ 
\ (_ o _) /|    (_,_)|\ (_ o _) /|    (_,_)|  \       /   |        \
 '.(_,_).' |_________| '.(_,_).' |_________|   `'-..-'    `--------`17-12-2026
 ```
 
 
 