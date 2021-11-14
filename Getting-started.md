## Getting started
This tutorial builds upon the [pyomyo Getting started tutorial](https://github.com/PerlinWarp/pyomyo/wiki/Getting-started), I recommend following it to play the Chrome Dino Game with the Myo first.
  
0. Clone this repo and run ``pip install -r requirements.txt``
1. Clone [pyomyo](https://github.com/PerlinWarp/pyomyo) locally, and use `pip uninstall pyomyo` then `pip install .` to install the developer version of pyomyo.
2. Install [OpenGloves](https://store.steampowered.com/app/1574050/OpenGloves/) on Steam. OpenGloves overrides SteamVR inputs, so remember to disable it when you want to use your normal controllers. 
3. Opt into the Open Gloves Beta (Steam, Library, Open Gloves Properties, Enable beta)
4. Open OpenGloves and change the Communication Method to NamedPipe, make sure to enable OpenGloves for the hand you want to control with the Myo. (If using the left, you may have to change the pipe in code from right to left.)
5. Start SteamVR and a game with finger tracking support such as Half Life Alyx. Make sure Myo Connect is not open and your dongle is plugged in.
6. Put your Myo on and let it warm up.
7. Confirm OpenGloves is getting the data using`python opengloves_tester.py` which allows you control SteamVR hands using a GUI.
8. To try proportional grasp control run: `python predictor_grasp.py` which closes your hand depending on values from the Myo.
9. To try a finger classifier run: `python predictor_basic.py`.
<p align="center">
<img src="https://media4.giphy.com/media/l8iIc79NucgFvLwR5B/giphy.gif?cid=790b7611c0040402f8e03c156b8b9df4e1b9b2c5e80b2e2b&rid=giphy.gif&ct=g" alt="SteamVR finger tracking" width="800"/>
</p>
  
The video above shows quick training of a finger classifier model using `predictor_basic.py`. Each number key on the keyboard corresponds to both a class and a finger. So resting the hand and pressing 0 will label incoming EMG data of a resting hand as resting. The pose handler takes in the predicted class number and then sends the appropriate signal to SteamVR.  
`predictor_basic.py` assumes the mapping:   
Class 0 - Rest  
Class 1 - Thumb curl  
Class 2 - Index curl  
Class 3 - Middle curl  
Class 4 - Ring curl  
Class 5 - Pinky curl  
Class 6 - Close fist  
  
Feel free to ask for further help in the Discord [here](https://discord.com/invite/mG58PVyk83).  

## OpenGloves info:  
For more info see the [OpenGloves wiki](https://github.com/LucidVR/opengloves-driver/wiki/Configuring-the-Driver).
  
The OpenGloves UI helps you manage your setup, you may wish to make a copy of the config.  
The config file is dependent on where you have installed OpenGloves, for example:  
``D:\Games\SteamLibrary\steamapps\common\OpenGlove\resources\settings``

To develop with OpenGlove, you may want to build it locally which may give you multiple copies of OpenGloves installed.  
SteamVR will prefer the locally installed version.   
In the openvr.paths file (``C:\Users\<user>\AppData\Local\openvr\openvrpaths.vrpath``, see [opengloves/building.md](https://github.com/LucidVR/opengloves-driver/blob/develop/BUILDING.md)) index in the driver array matters, so it'll prefer smaller indexes if you have two of the same driver name.
  
## Debugging  
Triple check you are still enrolled in the OpenGloves beta channel in Steam and that you have named pipe selected as the communication method, especially after any updates to OpenGloves.  
Always check the SteamVR developer console. It will launch in a web browser and log any errors that OpenGloves throws.  