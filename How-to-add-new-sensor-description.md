## Overview
The sensors are described in 2 files: [devices.xml](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/devices.xml) and devices.h. Both files contain the same information.
When an edition will be necessary, be sure that you will edit both files.

## Editing [devices.xml](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/devices.xml)

**NOTE:** YOU SHOULD MAKE THE SAME CHANGES IN **devices.h**
To update a information on devices.xml proceed as described below:
1. Do the necessary changes
2. Run the script [generateNewJavaClasses.sh](https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/xmlParser/generateNewJavaClasses.sh)

3. Recompile the project
4. (i)Open the project UICRFillerTool on NetBeans8.2, in left side, (ii)browse through the Files tab, (iii)right click in on 'build.xml' file, (iv) RunTarget>Other Targets>package-for-release. As shown in the image below:

[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/package-for-release.png|alt=octocat]]
|alt=octocat]]

**NOTE** YOU SHOULD MAKE THE SAME CHANGES IN devices.h

## Editing devices.h