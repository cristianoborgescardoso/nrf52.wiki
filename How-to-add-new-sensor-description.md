The sensors are described in 2 files: devices.xml and devices.h. Both files contain the same information.
When an edition will be necessary, be sure that you will edit both files.

To update a information on devices.xml proceed as described below:
1. Do the necessary changes
2. Run the script 'generateNewJavaClasses.sh'
3. Recompile the project
4. (i)Open the project UICRFillerTool on NetBeans8.2, in left side, (ii)browse through the Files tab, (iii)right click in on 'build.xml' file, (iv) RunTarget>Other Targets>package-for-release

https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/package-for-release.png

[[https://github.com/cristianoborgescardoso/nrf52/blob/master/nRF5_SDK_14.2.0_17b948a/UICRFillerTool/images/package-for-release.png|alt=octocat]]