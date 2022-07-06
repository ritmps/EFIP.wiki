## Finding IP over SSH
The easiest way to find your host computer's IP address in relation to this guide is if you are connected to your NVidia Jetson Nano over SSH. If you are SSH'd into your NVidia Jetson Nano, you can run the following command in the terminal to return your host computer's IP address:
```
echo $SSH_CLIENT | awk '{ print $1}'
```

## Linux
Your IP address can be found by running the following command in a terminal and looking under the section labeled with the type of connection you are using.
```
ifconfig
```

## MacOS
Your IP address can be found by 

## Windows
Your IP address can be found by taking the follwing steps:
1. Click the Windows "Start" button in the taskbar on your screen
2. Click on "Settings"
3. Click on "Network & Internet"
4. Go to the "Wi-Fi" tab
5. Click on the wireless network which you are currently connected to
6. Scroll down to the "Properties" section
7. Your IPv4 address should be listed next to "IPv4 address:"