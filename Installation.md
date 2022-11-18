## Setup Discord Application
1. Go to https://discord.com/developers/applications/ and create an application by clicking **New Application** button.  
The name you chose will be displayed as "Playing [your name]"
![image](https://user-images.githubusercontent.com/28094366/202455138-16a648e1-4b2e-42bf-a9d2-a99c3d3e0c44.png)


2. Copy the Numeric ID that's visible below "Application ID".
![image](https://user-images.githubusercontent.com/28094366/196678999-80779eb8-d469-4318-afa9-045cf89b212b.png)

## Installing this plugin
1. You can download the plugin on the [Release Page](https://github.com/Kenny-Hui/obDRPC/releases), the latest version should be located on the top.  
2. Click on the **Assets** text, it will expand that section and the files would be revealed.  
3. The **.dll** is the only file that's required to get this working.  
Some release will also have a **.pdb** file, these files are debug symbols which would help developer identify a crash easier, it is however optional.  
![image](https://user-images.githubusercontent.com/28094366/202457304-626fa371-a5ac-4b7e-bfda-ae81a0beb9a6.png)

4. Copy the dll (With the pdb if you downloaded it as well) to **<Your OpenBVE Installation/Data/InputDevicePlugins>**.  
5. Launch OpenBVE, Go to Options -> Next Page -> Input Device Plugin, select **Discord RPC** and click "Enable this Input Device Plugin".
![image](https://user-images.githubusercontent.com/28094366/196678453-816c33c5-3ce9-4b9b-9216-ea2a2a393f11.png)
6. Click the **Config** Button at the bottom, a new Window should pop up:  
![image](https://user-images.githubusercontent.com/28094366/202459952-d5521741-e657-4c03-9081-47134b189f84.png)
7. Paste in the Application ID obtained in **Step 2.** to the textbox next to **Application ID**  
8. You may now head to [Configuration Screen](https://github.com/Kenny-Hui/obDRPC/wiki/Configuration-Screen) to start configuring your RPC.