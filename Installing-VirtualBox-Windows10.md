# Installing VirtualBox and Windows10

1. **Download** and **Install** VirtualBox from their main site and install
    - [VirtualBox Downloads Page](https://www.virtualbox.org/wiki/Downloads)
    - If you are Windows select the Windows hosts link
    - If you are on Mac select the OS X hosts link
    - Go through normal installation procedures for your operating system

[[images/vboxdownload.png|alt=virtualbox download]]

1. Download the Microsoft Windows VirtualBox Image  - [Microsoft Windows Download Page](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)
    - In the Virtual machine drop-down select **MS Edge on Win10 (x64) Stable (15.15063)**
    - In the Select Platform drop-down select **VirtualBox**
    - Select Download .ZIP to download the Zip file

[[images/windownload.png|alt=windows10 download]]

1. After the file finishes downloading, unzip the file for your operating system to a location you can remember. The file should be named `MSEdge.Win10.RS2.VirtualBox.zip`

    - NOTE: Downloads folder is commin, but you may want to use this again and store somewhere more permanent since Downloads get deleted often. Also these images expire after 90 days, so if you keep this file you can install a new version repeatedly.

1. After extracting the .zip file you should have a file named `MSEdge - Win10_preview.ova`. This is a VirtualBox virtual machine snapshot, meaning you don't have to install the OS from scratch.


[[images/downloads.png|alt=virtualbox downloads]]

1. Double-click on that file and VirtualBox should open automatically and walk you through the installation steps for this virtual machine image.

1. Select all the default options and when you're done you should be able to start the image and log in as IEUser with password: `Passw0rd!`
