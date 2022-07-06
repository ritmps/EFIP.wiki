## IMPORTANT WARNING:
Under <ins>**NO CIRCUMSTANCES**</ins> should you <ins>**EVER**</ins> share your personal IP address with any untrusted sources online. We do not store personal IP information in any code within this repository and IP information should <ins>**NEVER**</ins> be stored here if you have the intent of forking and/or pushing this repo to GitHub.
> *Your IP address is essential for sending and receiving information online. But, if a hacker knows your IP address, they can use it to seize very valuable information, including your location and online identity. Using this information as a starting point, they could potentially hack your device, steal your identity, and more.*

Source: https://nordvpn.com/blog/what-can-someone-do-with-your-ip-address/

***

## GStreamer
Make sure that GStreamer is installed on both the host computer and the NVidia Jetson Nano. Installation steps can be found at the websites below:
- [MacOS]()
- [Linux]()
- [Windows]()

***

## Running RTP on NVidia Jetson Nano
To start the RTP stream, run the following commands:
```
cd ./EFIP/RTSP/
```
```
python3 rtp-stream.py -i "0.0.0.0" -p "5004"
```
*Make sure to replace 0.0.0.0 with your host computer's IP address. A guide on how to find your host computer's IP address can be found in the section labeled [Finding Your Computer's IP Address](https://github.com/ritmps/EFIP#finding-your-computers-ip-address)*

***

## Viewing an RTP Stream on the Host Computer
To view the RTP stream that you just started on the NVidia Jetson Nano, run the following command in a terminal:
```
gst-launch-1.0 -v udpsrc port=5004 caps = "application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96" ! rtph264depay ! decodebin ! videoconvert ! autovideosink
```