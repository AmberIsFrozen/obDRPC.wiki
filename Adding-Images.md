Sometimes you will see RPC with an icons like these:  
![image](https://user-images.githubusercontent.com/28094366/202466630-8c8a3199-7268-4516-9102-ee1ab39fa5de.png)

These are called Assets.  
Other than the aesthetic looks you can also configure it to set a text on hover, which is a great way to represent more information out of the limited spaces.

## Adding an assets
1. Go to the [Discord Developer Portal](https://discord.com/developers/applications), and click on your project.
2. Click the **Rich Presence** section on your sidebar. You should then see something like this:  
![image](https://user-images.githubusercontent.com/28094366/202467828-33ed174e-2816-4c15-a61c-f3f0f0701f20.png)
3. Click the **Add Image(s)** button, select your images, then give it a key (Basically an ID, you later have to reference this in the config screen)

## Showing the assets
1. Launch OpenBVE, go to Options -> Next Page -> Click on **Discord RPC** -> Click **Config**
2. You can then put the key in **Large Image Key** and it will display the image corresponding to that key  
A hover text is also possible by setting the textbox on the right.  
![image](https://user-images.githubusercontent.com/28094366/202468778-a69b9b38-c0ea-4db9-9e70-fed32ae087f0.png)  
The Large Image is the main icon displayed, while the Small Image is the icon on the bottom right of the Large Image, cropped as a circle.