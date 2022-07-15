## Setup
This is a step by step process on how to create the Docker Container for this repository, step by step, using VSCode.

This guide assumes you have already installed VSCode on your machine, connected to a NVIDIA Jetson Nano in VSCode over SSH, and cloned this repository.

In VSCode while connected to the Jetson:

### Step 1: _Install the "Remote-Containers" extension for VSCode_

Go to the `Extensions` tab or press `Ctrl+Shift+X`

![VSCodeExtension](https://user-images.githubusercontent.com/89318143/179260789-7cea4f2f-9f07-4233-8ce1-08bd711ac2a1.png)

In the search box type: `Remote Containers`

![Remote_Containers_Extension1](https://user-images.githubusercontent.com/89318143/179262360-5ab07790-d682-49a7-af1b-ebd257b49115.png)

Find the extension `Remote - Containers` by Microsoft

![Remote_Containers_Extension2](https://user-images.githubusercontent.com/89318143/179262389-a076ce3d-7e6a-40a8-8c10-dbf406d38035.png)

Click the `install` button

![Remote_Containers_Extension3](https://user-images.githubusercontent.com/89318143/179262404-a9e601cc-7e83-417c-b867-724b6fc8bf89.png)

### Step 2: _Reopen the repository in a container_

In the bottom left-hand corner of your screen, press the green remote connect button

![SSHJetson](https://user-images.githubusercontent.com/89318143/179265429-a94488fb-6d80-490e-aa40-efa1237e0cd3.png)

In the prompt that opens, click `Open Folder in Container...`, select the current folder where the Github Repository is being stored, and click okay.

![openfolderincontainer](https://user-images.githubusercontent.com/89318143/179265781-58b2de06-8255-464f-aee2-d2bb3430d62e.png)

There you go! That's all there is to it! If you want to exit the container or reopen the container after you've exited, see the next section, [Opening and Closing the Container](#Opening-and-Closing-the-Container)

***

## Opening and Closing the Container