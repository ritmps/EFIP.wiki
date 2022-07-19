_A guide can also be found on the NVIDIA developer website [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)_

## Writing SD Card Image
### Download the SD Card Image
[Jetson Nano Developer Kit SD Card Image Download](https://developer.nvidia.com/jetson-nano-sd-card-image)

### Format the microSD Card
Using the SD Memory Card Formatter from the SD Association:
1. Under "Select card" select the card drive associated to the microSD card
2. Under "Formatting options" select "Quick format"
3. Leave "Volume label" blank
4. Click "Format" and agree to the dialog

### Write the SD Card Image to the microSD Card
Using Etcher:
1. Insert the microSD card into your computer
    * If asked to format the disk, select cancel
2. Click "Select image" and Select the Jetson Nano Developer Kit SD Card Image
3. Click "Select drive" and select the microSD card
4. Click "Flash!" and wait for the process to finish
    * If at any point a prompt appears to format the disk, hit cancel

## Setup and First Boot
### Setup
1. Insert the microSD card with the Jetson image into the Jetson nano
2. Connect your computer to the Jetson Nano's micro-USB port
3. Plug the Jetson Nano into power and wait 1 minute for it to power up
4. Go to "Device Manager" on your computer
5. Open the section labeled "Ports (COM & LPT)" to find the COM port number for "USB Serial Device"

[[https://user-images.githubusercontent.com/89318143/179808138-ac5a62a5-e0f7-4333-a724-6b402fbf562e.png | width=750px]]

6. Ensure you have the correct port number by double clicking each USB serial device and going to the "Details" tab
    * The VID should be 0995
    * The PID should be 7020

[[https://user-images.githubusercontent.com/89318143/179809082-6ac6c9c5-f58d-4510-a9fd-7a6383f02114.png | width=700px]]

