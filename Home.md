# PyGloves
<p align="center">
<img src="https://media0.giphy.com/media/zKslp7Cgrf56l3poxq/giphy.gif" alt="SteamVR finger tracking" width="800"/>
</p>
  
Welcome to the pygloves wiki!
This repo contains the culmination of my undergraduate dissertation. A year was spent on trying to predict finger positions from EMG data using the Myo armband. 

Over the last year I have made:
1. [pyomyo](https://github.com/PerlinWarp/pyomyo)  
Pure Python, multithreaded, cross platform driver for the Thalmic Myo, the first to use all three Myo Modes, including the secret one.
    
2. [NeuroBreakout](https://github.com/PerlinWarp/Neuro-Breakout)  
An example showing how to use the Myo for 1D regression.  
   
3. [MatplotLeap](https://github.com/PerlinWarp/MatplotLeap )  
Higher dimension regression needs good labels, the Leap Motion was one I tried. MatPlotLeap shows how to use the Leap with Python.  
 
4. NeuroLeap (Not yet open source)  
Models and tools for predicting LeapMotion data from EMG.  
  
5. pygloves / NeuroGlove (This repo)  
Models and tools for predicting 5 finger curl using EMG and LucidGloves for labelling.
  
6. [pygloves-utils](https://github.com/PerlinWarp/pygloves-utils)  
Parts of pygloves I thought would be useful for LucidGloves users.  
  
## Related Papers
**Using a dataglove:**  
A. Pallotti, G. Orengo, and G. Saggio, “Measurements comparison of finger joint angles in hand postures between an sEMG armband and a sensory glove,” Biocybernetics and Biomedical Engineering, vol. 41, no. 2, pp. 605–616, Apr. 2021. - [Paper link](https://www.sciencedirect.com/science/article/abs/pii/S0208521621000322)

**Using a Leap Motion:**  
NeuroPose: 3D Hand Pose Tracking using EMG Wearables - [Paper link](https://dl.acm.org/doi/abs/10.1145/3442381.3449890)  
  
F. Quivira, T. Koike-Akino, Y. Wang, and D. Erdogmus, “Translating sEMG signals to continuous hand poses using recurrent neural networks,” in 2018 IEEE EMBS International Conference on Biomedical Health Informatics (BHI), Mar. 2018, pp. 166–169. - [Paper link](https://www.researchgate.net/publication/323726328_Translating_sEMG_Signals_to_Continuous_Hand_Poses_using_Recurrent_Neural_Networks) 
  
I. Sosin, D. Kudenko, and A. Shpilman, “Continuous Gesture Recognition from sEMG Sensor Data with Recurrent Neural Networks and Adversarial Domain Adaptation,” in 2018 15th International Conference on Control, Automation, Robotics and Vision (ICARCV), Nov. 2018, pp. 1436–1441. - [Paper link](https://www.researchgate.net/publication/347398295_Continuous_Gesture_Recognition_from_sEMG_Sensor_Data_with_Recurrent_Neural_Networks_and_Adversarial_Domain_Adaptation)
  