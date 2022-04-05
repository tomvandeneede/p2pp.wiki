# Uploading files to P3

## Pre-requisites

* Uploading files to P3 / P3Pro is available as of version **8.0.28** of P2PP.
* files **cannot exceed 1GB** in size
* enable the file uploading and online interface in the P3 setup menu 

![image](https://user-images.githubusercontent.com/45884325/156899752-09948bc3-f36f-4be6-83cd-13173eda4193.png)

## Configuration

Add the following configuration items to your specifying the address where to send the file to.   The P3_UPLOADFILE command is the trigger for sending the file to the printer.

```
;P2PP P3_HOSTNAME=[hostname or IP address of P3]
;P2PP P3_UPLOADFILE
```



Optionally you can also add the following line
```
;P2PP P3_SHOWPRINTERPAGE
;P2PP P3_ROTATEINTERFACE
```

The P3_ROTATEINTERFACE parameter only applies if you are operating the P3 in a rotated screen configuration (upside down)

This command will open a browser to the printer after successfully uploading the file so you can start the print if you like from your computer.

After running P2PP with upload and webbrowser the screen should look as follows:
![image](https://user-images.githubusercontent.com/45884325/156881326-741b0225-3096-4ea1-9834-6e6448bdd279.png)




