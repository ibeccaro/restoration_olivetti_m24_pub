# Olivetti M24 restoration

![M24](img/m24.jpeg)
A friend came with this untested M24 he wanted to restore.

The machine was not powered on since years so before the the first poweron attempt at least a deep cleaning was needed.

At the first poweron attempt (AFAIK its X2 caps are not as dangerous as RIFA are and no, i did not test the PSU output first!) the machine gave no signs of life, no fans, nothing, so the hope was for a bad power supply, and actually it was.
 
By replacing the psu with a known working one the M24 powered on regularilly (these machines are quite mules) with the hard disk spinning but not being detected, the monitor flickering vertically and some missed keystrokes.

## Dissassembly
Disassembling the M24 was as always easy, two screws on the back of the CPU for the upper cover and two others for the lower one. By removeing the upper cover you get access to the video card, the bus converter board with custom olivetti slots extension to 8 bit isa, the mfm hard disk controller, the PSU and the drives castle.

![upper internals](img/upper_internals0.jpeg)
![upper internals video card](img/upper_internals2_video_card.jpeg)

the video card is the classic GO380 with its db25 output and its Motorola 6845 crt controller (Documentation included from the quick service guide)

![upper internals video card](img/upper_internals2_video_card2.jpeg)
![upper internals video card](img/video_card_go380.svg)

as you can see the graphic card has its 4 connectors for bus in the lower side: the first two connector set is for the bus converter, the second set is for the mainboard, between them is the connection to the PSU wich takes power and delivers to bus converter and mainboard, and additional 12v input from PSU is on the right, just above the monitor db25 connector
![upper internals video card](img/video_card_go380_1.png)
![upper internals video card](img/video_card_go380_2.png)

The PSU is the canonical Alitec LA16 220VAC, with its particular connections

![Upper internals PSU connections](img/upper_internals3_psu_conn.jpeg)

The drive castle consists of the miniscribe mfm hard disk, and a 5,25 floppy disk drive both of wich i did not take notice of the model, sadly.

![Upper internals Drive castle and conn](img/upper_internals_drive_castle1.jpeg)
![Upper internals Drive castle and conn](img/upper_internals_drive_castle2.jpeg)
![Upper internals Drive castle miniscribe hdd](img/upper_internals_drive_castle_hdd_miniscribe.jpeg)

After accessing the upper part of the machine i went to check the mainboard by removing the lower cover of the machine, exposing the real mainboard.

![Lower cover removal](img/lower_cover0.jpeg)
![Lower cover removal](img/lower_cover.jpeg)

This is the mainboard exposed: on the left the db9 for the keyboard and db25 for serial and parallel, in the lower site edge connetors to the graphic card, on the left, the reset switch and the speaker just below the Varta battery
![Mainboard](img/mainboard_2.png)
![Mainboard](img/mainboard_3.png)

intel 8086-2 CPU and socket for intel 8087 coprocessor
![Mainboard](img/mainboard_8086.jpeg)

despite the abundand dirt covering many parts of the mainboard the Varta battery was in extremely good conditions, with some dust on it, but without any kind of deposits on it or on the components around it, i proceeded to immediate removal of the battery.
![Mainboard](img/mainboard_varta.jpeg)

As i said despite the abundant dirt around, there was no signs of deposits or oxydation on the mainboard. Here is the graphic card and psu connection area
![Mainboard](img/mainboard_1.jpeg)

These are the two dip switches set, definining various options from the machine like how much RAM is installed and how (mainboard, chips, expansion card), floppies installed and their behavious, hard disk management, coprocessor etc
![Mainboard](img/mainboard_dip.jpeg)

Documentation for those dip switches is available in the quick service guide available also in this repo.

## The ANK2462 Keyboard 2
The computer came with an ANK2642 Keyboard 2 with the old QZERTY italian layout
![Mainboard](img/kbd4.jpeg)
![Mainboard](img/kbd2.jpeg)
![Mainboard](img/kbd3.jpeg)

Wonderful as all the ANK db9 keyboards from Olivetti it also need some deep cleaning and fix since it misses keystrokes more often than its necessary, The cable was in extraordinary good condition (too often the plastic sleeve deteriorates and disintegrate)
![Mainboard](img/kbd1.jpeg)

My friend said he'll do this himself, so i'll just add a pair of photos of the switches for his convenience and reference, after the keycap is carefully extracted you can remove the switches from the keyboard by gently pressing the side tabs of the switch.
I highly recommend not to remove the metal protection around the keyboard pcb.

![Mainboard](img/kbd_switches_2.jpeg)
![Mainboard](img/kbd_switches_1.jpeg)




## MFM Hard Disk restoration "The M24 Curse"
The controller was an ST506 Olivetti GO391 and the hard disk a miniscribe 5,25" half size unit, possibly a Miniscribe 3425 as from working configuration (documentation is present in this repository)

![Go391](img/mfm_hdd_controller_go391_1.jpeg)
![Go391](img/mfm_hdd_controller_go391_2a.jpeg)


the controller, as it happens for other Olivetti MFM controllers, is a Western Digital, in this case a WD1002S-WX2, rebranded and with the ROM stripped for use with M24 system ROM.
![Go391](img/mfm_hdd_controller_wd1002s-wx2_1.jpg)
![Go391](img/mfm_hdd_controller_wd1002s-wx2_2.svg)

The first intervention was to make the hard disk work again, and it came out both mainboard dip switches and controller jumpers was pseudo randomly configured, in particular non-existant controller bios was enabled and headscurrent settings was wrong. 

After desc the POST (resident diagnostic v.1.36 (1984/85) as from photos) detected 1 hard disk present but is still not booting.


Booting from the customer disk (image prensent in this repo) the diagnostic started regularilly but the hard disk was still not detected nor working (LLF luckilly failed).

I removed the disk cables to make some mechanical intervention on the disk itself (a bit of oil on stepper motor and so) and reconnecting it i noticed the labels indicating the upper and lower sides of the controller connection were misplaced, the control cable was connected upside down. 

Reconnecting it in the correct way made the hard disk start regularilly with the machine booting from it to MS-DOS 2.11 prompt, with its old content still available and ready to be backed up.

![MS-DOS 2,11](img/screen_msdos211.jpeg)

I call this odd situations, presenting regularilly on every M24 i encountered, **"the M24 curse"**: NO WAY you'll find one with the controller jumpers configured correctly and this one in particular had the mainboard dip switches configured badly and the control flat cable reversed also.


## Monitor Restoration
I actualy never opened an M24 monitor (a monochrome Hantarex MDU1231 from Florence rebranded int this case), so i have to thank Antonio Busi, a former olivetti technician, for pointing me immediatly towards the right direction for the trimmers to touch.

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

Sadly i do not possess an MFM emulator like this one [MFM Hard Disk Reader/Emulator](https://www.pdp8online.com/mfm/) able to take images of the disk, nor and appropriate linux (or other os) box active to use the isa 8 bit controller directly. 

So i proceeded to connect a laptop linux box with serial RS232 and a null modem cable and transferred the data on the disk with Telix 2 on m24 to minicom on linux.

The direct transfer gave often errors so i processed files with pkzip to compress every single directory (including root) and transferring the zip files

the softwares used and the hard disk content are present in this repository


![Monitor internals](img/telix.jpeg)


## Software reinstall to obtain a "clean" machine
After backing up content i proceeded to "clean" it and resinstalling software from scratch. I got some write error so i proceeded with a new LLF booting from the Customer Test disksette.

I chosed to install and AT&T 6300 MS DOS 3.30, since it is the US market version of M24 and i already have a complete set of diskettes ready. Booting from the START disk from the dos prompt

```
A:>SELECT A: C:\DOS 039 IT
```

same for Support and Operating disks, wich may also be copied manually, then i copied manualli help and tutorial.

After that, once telix was installed, i proceeded with serial transfer of further software to install
<br>
<br>
<br>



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
 
 
 