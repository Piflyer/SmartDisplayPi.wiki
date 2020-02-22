To launch setup on your SmartDisplayPi, head over to settings and click on "Launch Setup Wizard". Follow the instructions provided in the wizard. You will need to SSH into the Pi, and you will need a keyboard to complete the setup. 
## NOTE:

* You will need to either set your calendar public or login to Google Chromium with your account
* To login, run `sudo nano /home/pi/.Xsession` and delete _everything_ after `chromium-browser`. Reboot and once you log in, revert back by following the kiosk.sh file.
* _Please_ run `cd SmartDisplayPi && git pull` to update any repo changes
* Be patient with the installga.sh. You will need to login via the link provided eventually.
* To go back, simply drag your finger from the left side of the screen to the middle, and vice versa to go forward (similiar to Android 10 gestures)
* For Youtube, you may need to spam to go back, as it redirects _a lot_
