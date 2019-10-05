# Software options for developing for the OpenSource-EBike-firmware

The steps are shown for OSX but for other operating systems the steps are also applicable.

## Step 1 - Install JDK
Download and install the most current version of jdk (Java Development Kit) from the site: [link](https://www.oracle.com/technetwork/java/javase/downloads/index.html)

## Step 2 - Install Eclipse
Download and install Eclipse prepared for C/C++ development: "Eclipse IDE for C/C++ Developers" from the website: [link](https://www.eclipse.org/downloads/packages/). After installing you can close Eclipse.

Step 3 - Install ARM toolchain
Download and the GNU ARM toolchain from the website: [link](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)
Put in a separate folder, I've put all my development tools in a folder in my HomeFolder called "Development".
There you unpack the package. Use your command line tool of choice to go to this folder and dive into the 'bin' folder, run the command "arm-none-eabi-gcc --version". If this shows the below code then the toolchain is working.

Step 4 - Install STM32 tools
Start Eclipse and go to Help->Marketplace, wait for the marketplace to update. Then type "GNU ARM" in the search field, the top result should show "GNU ARM Eclipse" press the install button. Wait for it to install, Eclipse will ask for a restart, you can do so.
When Eclipse is restarted close the welcome screen and click in the toolbar on the icon "Packs", in the new window click on the double arrow sync icon called "Update the packages definitions from all repositories". Wait for it to sync.
Once the sync is completed you can find in the left pane in the tree the "STMicroelectronics" folder, unfold it and search for "STM32F1 Series". In the middle pane right click on the STM32F1xx file and click install.
When the installation is done you can close the packs windows (on the right most icon right mouse click a choose close)

Step 5 - Import project from Github.
Open a browser and navigate to the OpenSource-EBike-firmware github site ([link](https://github.com/OpenSource-EBike-firmware)) and into the "Color_LCD" repository click on the clone/copy dropdown arrow and copy the 'url'.
Open Eclipse and click in the menu bar on 'File' and navigate to 'import'. Search for the option "Git", unfold it and select "Projects from Git", click 'Next'. Select the option "Clone URL", click 'Next', the URL is automatically pasted, if not, copy and paste it yourself. Click 'Next'. Select the 'master' repository, click 'Next', change the location as you like and make sure the 'master' branch is selected. Click 'Next'. Select the option button 'Import existing Eclipse projects' and uncheck the 'search for nested projects' and click 'Finish'.


Step 6 - Compile and Flash

