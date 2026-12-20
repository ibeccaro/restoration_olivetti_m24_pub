# About the orginal hard disk content backup

Every zip file is generated with PKZIP from root directory c:\ with a command like

```pkzip -a -r firname>.zip <dirname>\*.* ```

so it MUST be copied in a <dirname> directory and unzipped there, like:

```
C:\> mkdir dirname
C:\> copy dirname.zip dirname
C:\> cd dirname
C:\> pkunzip dirname.zip
```

except for rootc.zip, wich MUST be installed in root and unzipped there

| File | Content Description |
|------------|-----------------------------------------------------------------|
| 	ESAWORD.ZIP | Esaword |
| INS.ZIP | |
| LICIA.ZIP | |
| MRH.ZIP | |
| PCT.ZIP | PC Tools? |
| PM.ZIP | Page Maker? |
| PREVENT5.ZIP | |
| SPIGA.ZIP | Spiga |
| TELIX.ZIP | not part of the original content, TELIX comm |
| ROOTC.ZIP | root dir, autoexe, config, some bat and all dos installed here (!)|
| msdos211.img | image of a bootabel MS-DOS 2.11 diskette created on this M24 |
| msdos211_1.img | backup of the DOS 2.11 installed on M24 disk 1 |
| msdos211_2.img | backup of the DOS 2.11 installed on M24 disk 2 |


attached in this repo is a boot dos 360k disk image in different formats (raw, imd, td0), wich can be possibly used to boot the emptry machine, format and sys the hard disk to make it bootable with the correct dos version and later unzip the dirs files, for the transfer use the also attached telix 360kb disk image to transfer the zip files to decompress to the clean machine over a RS232 null modem cable.

A notice about the original MS-DOS 2.11 installation, the DOS files were installad all in the root directory of the hard disk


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
 