To update the SDK software on a Control Hub without Android Studio or adb follow these steps.

1. Acquire the 4.0 or later robot controller apk, FtcRobotController-release.apk, from [here](https://github.com/ftctechnh/ftc_app/releases)

2. Apply power to the Control Hub, wait for it's LED to enter a steady short blue, long green, blink pattern indicating that it is finished booting, and then connect to the SSID Access Point it is broadcasting as you would connect to any wifi network.  The SSID should be printed on a sticker on the bottom of the Control Hub.  If it is not, the SSID should be named FTC-something.

3. Point your browser at http://192.168.43.1:8080.  That should bring up the Program and Manage page on the Control Hub.

4. On the ribbon at the top click on Manage.  That should bring up a page with an update option.

![](https://github.com/cmacfarl/ftc_app/blob/master/doc/media/ManagePage.PNG)

5. Under "Update Robot Controller App & Reboot" click Select App and navigate to the FtcRobotController-releases.apk file you downloaded in step 1.

6. Click "Update & Reboot" and wait for your Control Hub to finish the install and reboot.

![](https://github.com/cmacfarl/ftc_app/blob/master/doc/media/update.PNG)

That's it.  You should now be running the version of the SDK you downloaded in step 1.






