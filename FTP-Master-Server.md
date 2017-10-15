Installation:

Note, the FTP master server should only be installed on theatrix1. Only one master server is required. It is recommended that this unit have a larger SD card than others.

Begin with a fresh install of Raspbian Jessie, and install the network settings as detailed on the [Looper](Looper) page.

Run the script to install the main ftp server:
`~/theatrix/relaytv/installftp.sh`

You will be asked to specify a password for the "content" user. This is the user who will log in via ftp and manage the content on the device, adding and removing content from the target folders. 

And you're done! Reboot the unit and begin managing content. 