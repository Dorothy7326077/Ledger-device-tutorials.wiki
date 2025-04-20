In the case that you are experiencing a connection issue when connecting your Ledger device to Ledger Live, there are ways to troubleshoot the problem and fix it.

<img height="459" width="1024" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/1-129-1024x459.png" />

Depending on the operating system you use in running the Ledger Live desktop application, the process to troubleshoot this issue will differ.

**Please download the last update of Ledger Live Application:**
--------------------------------------------------------------

### [**1.Ledger Live for Windows 10/11**](https://bither.org/download.ledger.com/ledger-live-desktop-win.exe)

### [**2.Ledger Live for MAC**](https://bither.org/download.ledger.com/ledger-live-desktop-mac.dmg)

### [3.Ledger Live for Android](https://bither.org/download.ledger.com/ledger-live-desktop-android.apk)

### Before you start

1. Make sure that you are not using an old OS version, as the recent version of Ledger Live is only compatible with Windows 10 or above and macOS 10.14 or above.
2. Ensure that all applications and browser extensions are fully closed before attempting to connect your Ledger Wallet to Ledger Live — this makes it impossible for other applications to interfere with the connection.
3. Try “Genuine Check” to verify whether your nano is genuine.
4. Try restarting your computer or mobile device before connecting.

If after trying the above tips and the issue of your Ledger Wallet not connecting to Ledger LIve persists, continue to further troubleshoot the issue with the below solution.

## **Windows**

### **Method 1:** Update your computer drivers

Your computer might be lacking the necessary drivers required to connect Ledger Wallet to Ledger Live.

Navigate to the device manager on your windows device and search automatically for updated driver software.

<img height="811" width="854" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/2-103.png" />

To do this

1. Navigate to the search bar on your computer.
2. Enter device manager and select device manager.
3. Locate the name of the Ledger device you want to update under “Universal serial bus devices”
4. Right-click on it and select Search automatically for updated driver software.
5. If there’s an updated driver available, select it and update.

### **Method 2:** Run the Ledger Live application as administrator

In most cases, you only need to run the Ledger Live application as administrator to fix the connection issue.

<img height="840" width="694" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/3-114.png" />

To do this

1. Right-click on the Ledger Live application icon on your computer
2. Select Run as administrator and choose “Yes” when you are prompted with the notice to allow the app to make changes to your device. 

This gives the Ledger Live application permission to communicate between your Ledger device successfully.

### **Method 3:** Use another cable or try another USB port

Sometimes the issue of your Ledger Wallet not being connected to Ledger Live might be from the cable you are using to connect your Ledger device to the computer, trying another cable might fix your issue.

<img height="347" width="497" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/4-104.png" />

Also, make sure that the cable is well inserted into the USB port of your computer. When the issue persists, it’s important to get another cable and try connecting your Ledger device to the computer again.

If trying another cable didn’t fix your connection issue, try connecting the cable to other USB ports on your computer in case the previous port you tried is faulty.

### **Method 4:** Turn off Antivirus and VPN

Anti-virus on your computer can restrict your Ledger device from connecting to Ledger Live.

<img height="542" width="1024" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/5-101-1024x542.png" />

To fix this

* Try turning off the anti-virus, firewall, and VPN on your computer before trying to connect your Ledger device to the Ledger Live application again.
* In case, you don’t want to turn off your anti-virus entirely, you can add the Ledger Live application to the list of exclusions in your anti-virus.

## **MacOS**

### **Method 1:** Give full disk access to the Ledger Live application

<img height="473" width="1024" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/6-95-1024x473.png" />

To do this

1. Open system preferences
2. Navigate to security & privacy
3. Select the Privacy tab

<img height="159" width="1024" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/7-78-1024x159.png" />

1. Select Full Disk access on the left corner of the screen and then click on the locked key below the screen to unlock with your credentials.

<img height="643" width="939" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/8-90.png" />

1. Now click on the plus sign and enter Ledger Live in the search bar. Click open to add it to Full Disk Access.

<img height="348" width="885" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/9-68.png" />

1. **Method 2:** Use another cable or try another USB port

Sometimes the issue of your Ledger Wallet not being connected to Ledger Live might be from the cable you are using to connect your Ledger device to the computer, trying another cable might fix your issue.

<img height="419" width="612" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/10-57.png" />

Also, make sure that the cable is well inserted into the USB port of your computer. When the issue persists, it’s important to get another cable and try connecting your Ledger device to the computer again.

If trying another cable didn’t fix your connection issue, try connecting the cable to other USB ports on your computer in case the previous port you tried is faulty.

### **Method 3:** Turn off Antivirus and VPN

Anti-virus on your computer can restrict your Ledger device from connecting to Ledger Live.

To fix this

* Try turning off the anti-virus, firewall, and VPN on your computer before trying to connect your Ledger device to the Ledger Live application again.
* In case, you don’t want to turn off your anti-virus entirely, you can add the Ledger Live application to the list of exclusions in your anti-virus.

## **Linux**

### **Method 1:** Set up udev rules

Setting up udev rules will allow the Ledger device attached to your Linux computer to connect with Ledger Live successfully. This means that the program Ledger Live will not be running as an unprivileged but instead as an administrator.

<img height="502" width="1024" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/11-1024x502.jpg" />

To do this

1. In most cases, some driver/software packages provide udev rules you can use when installed. So be sure to check the */etc/udev/rules.d/* folder to see if there’s anything installed already.
2. If not, open the terminal on your computer.
3. Use the following code snippet to set up udev rules:

*wget -q -O –* [*https://raw.githubusercontent.com/LedgerHQ/udev-rules/master/add\_udev\_rules.sh*](https://raw.githubusercontent.com/LedgerHQ/udev-rules/master/add_udev_rules.sh) *| sudo bash*

1. Now try to connect your Ledger Wallet to Ledger Live.

### **Method 2:** Try another cable or USB port

Sometimes the issue of your Ledger Wallet not being connected to Ledger Live might be from the cable you are using to connect your Ledger device to the computer, trying another cable might fix your issue.

<img height="408" width="612" alt="How to fix Ledger Wallet not connected to Ledger Live" src="https://howtoledger.com/wp-content/uploads/2025/03/12-8.png" />

Also, make sure that the cable is well inserted into the USB port of your computer. When the issue persists, it’s important to get another cable and try connecting your Ledger device to the computer again.

If trying another cable didn’t fix your connection issue, try connecting the cable to other USB ports on your computer in case the previous port you tried is faulty.

### **Method 3:** Turn off Antivirus and VPN

Anti-virus on your computer can restrict your Ledger device from connecting to Ledger Live.

To fix this

* Try turning off the anti-virus, firewall, and VPN on your computer before trying to connect your Ledger device to the Ledger Live application again.
* In case, you don’t want to turn off your anti-virus entirely, you can add the Ledger Live application to the list of exclusions in your anti-virus.

## **Android and iOS**

If you are using Ledger Live mobile to connect to your hardware device and experience connection issues.

To fix this

1. Make sure that you are using the appropriate OTG data cable.
2. OTG cable might be damaged: change your OTG cable and try connecting your Ledger device.
3. Give Ledger Live application permission to access your device storage.
4. Restart your device.

**Note: restart your device after trying each solution.**

If your issue is still not solved after trying the above solution according to your operating system (OS), [**contact Ledger support**](https://support.ledger.com/hc/en-us/related/click?data=BAh7CjobZGVzdGluYXRpb25fYXJ0aWNsZV9pZGwrCBHhjdAFBDoYcmVmZXJyZXJfYXJ0aWNsZV9pZGwrCNWO18YaADoLbG9jYWxlSSIKZW4tdXMGOgZFVDoIdXJsSSIwL2hjL2VuLXVzL2FydGljbGVzLzQ0MjMwMjAzMDY3MDUtQ29udGFjdC1VcwY7CFQ6CXJhbmtpBg%3D%3D--137ceb47046af01ce1b481ed55d1532b5a6d5c41).