## Connecting devices via Wi-Fi

1. You need to connect your device to your computer via USB cable. Make sure USB debugging is working. You can check if it shows up when running adb devices.
Run `adb tcpip 5555`

2. Disconnect your device (remove the USB cable). 
3. Go to the Settings -> About phone -> Status to view the IP address of your phone. 
Run `adb connect <IP address of your device>:5555`
4. If you run adb devices again, you should see your device. 

Now you can execute adb commands or use your favorite IDE for android development - wireless! Sometimes we get error while adb connect to fix issues, error like `error: device offline`, run below two commands:

1. `adb kill-server`
2. `adb start-server`
