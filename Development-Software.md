= Development Software =

== Step 1 - Install JDK ==
Download and install the most current version of jdk (Java Development Kit) from the Oracle website [https://www.oracle.com/technetwork/java/javase/downloads/index.html link].

== Step 2 - Install Eclipse ==
Download and install Eclipse prepared for C/C++ development: "Eclipse IDE for C/C++ Developers" from the website [https://www.eclipse.org/downloads/packages/ link]. After installing you can close Eclipse.

== Step 3 - Install ARM toolchain ==
Download and install the GNU ARM toolchain from the website [https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads link].
Move the package to a separate folder, I've put all my development tools in a folder in my HomeFolder called "Development".
There you can unpack the package. Use your command line tool of choice to go to this folder and dive into the "bin" folder, run the command "arm-none-eabi-gcc --version". If this shows the below code then the toolchain is working.
<pre style="color: silver; background: black;">
$ bin/arm-none-eabi-gcc --version
arm-none-eabi-gcc (GNU Tools for Arm Embedded Processors 8-2019-q3-update)
8.3.1 20190703 (release) [gcc-8-branch revision 273027]
Copyright (C) 2018 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
</pre>


== Step 4 - Eclipse Install STM32 tools ==
Start Eclipse and go to Help->Marketplace, wait for the marketplace to update. 
[[images/Eclipse_Help_Marketplace.png]]

Then type "GNU ARM" in the search field, the top result should show "GNU ARM Eclipse" press the install button. Wait for it to install, Eclipse will ask for a restart, you can do so.
[[images/Eclipse_Marketplace.png]]

When Eclipse is restarted close the welcome screen and click in the toolbar on the icon "Packs", in the new window click on the double arrow sync icon called "Update the packages definitions from all repositories". Wait for it to sync.
Once the sync is completed you can find in the left pane in the tree the "STMicroelectronics" folder, unfold it and search for "STM32F1 Series". In the middle pane right click on the STM32F1xx file and click install.
When the installation is done you can close the packs windows (on the right most icon right mouse click a choose close)

== Step 5 - OpenOCD ==
...info...

== Step 6 - Eclipse Import project from Github ==
Open a browser and navigate to the github site and into the "OpenSource-EBike-firmware/Color_LCD" click on the clone/copy dropdown arrow and copy the "url".
Open Eclipse and click in the menu bar on "File" and navigate to "import". Search for the option "Git", unfold it and select "Projects from Git", click "Next". Select the option "Clone URL", click "Next", the URL is automatically pasted, if not, copy and paste it yourself. Click "Next". Select the "master" repository, click "Next", change the location as you like and make sure the "master" branch is selected. Click "Next". Select the option button "Import existing Eclipse projects" and uncheck the "search for nested projects" and click "Finish".

== Step 7 - Eclipse Compile and Flash ==
...info...