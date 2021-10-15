***
**This page offers reference configurations for several printers as well as tips and tricks to make your installation as seamless as possible.  If you notice mistakes or have suggestions for additional information to be added onto this page feel free to post on the Facebook P2PP Community Help Page**
***

# Prusa Research

## MK3(S)
### Startup G-code (Prusa Slicer "Printer Settings" Tab, Custom G-code menu)

```
PALETTE Model specific configuration:

```
; No additional specification is needed for PALETTE 2 or PALETTE 2 PRO

; Add this line if you have a PALETTE 3 printer (4 color version)
;P2PP PALETTE3

; Add this line if you have a PALETTE 3 PRO printer (8 color version)
;P2PP PALETTE3_PRO
```


```
;P2PP PRINTERPROFILE=<enter your printerprofile id here>
```


### Tips and Tricks

* Prusa MKS3 is the easiest printer to configure.  As this was the default printer when P2PP was released most of the default settings that come with P2PP are chosen for this very printer. 
 

## Mini
### Startup G-code

`
;P2PP PRINTERPROFILE=<enter your printerprofile id here>
`

### Tips and Tricks

# Ender