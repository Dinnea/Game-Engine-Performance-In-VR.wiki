# VR Performance in Unity vs Unreal
## Introduction
VR is a relatively new field of game development, but has generated quite a lot of excitement, with many companies and solo developers delving into it. VR is quite unique, in the sense that it offers a potential to allow the user to fully immerse themselves in the application. Despite this potential, the VR market is facing some challenges. VR headsets are known to cause discomfort and motion sickness - dizziness, nausea, headaches etc. 60+ fps is typically preferred in any game, but in traditional video games frame rates as low as 30 per second are still considered playable, but this may not be the case for VR games. According to research conducted by Chen Zhang for ICISCAE, low frame rates are correlated with a drastic increase in the likelihood of experiencing discomfort. Any frame rate below 60 fps is uncomfortable, with below 50 fps being where the discomfort typically gets much worse. Another challenge is the price of VR headsets - these are expensive, which leads consumers to often chose lower end, more affordable devices. According to International Data Corporation, in  2022 Meta has captured over 80% market share - IDC cites _"the affordably priced Meta Quest 2"_ as the reason for the company's market domination.

For those reasons I intend to investigate whether Unreal or Unity game engines offers better performance optimization, with testing being done using applications built directly to the Quest 2. This research will only take into account the amount of identical objects present in the scene, and the topic can be further investigated by comparing VFX, animations et cetera, to determine preferable engine for the type of application created.


## **Evaluation proposal:** 
**Create identical scenes in both Unity VR and Unreal VR and compare how well the applications perform, when rendering high amounts of identical models.**

## Testing procedure

**Independent variables:** 
* count of objects in the scene 
* engine used.

**Dependent variables:**
* fps
* MAYBE cpu usage
* MAYBE gpu usage

**Controlled variables:**
* triangle count on mesh
* object layout in scene
* programs running in the background

## Tutorials used:
1. Unity VR integration is based on [this tutorial](https://www.youtube.com/watch?v=HhtTtvBF5bI) by Valem Tutorials/
2. Unreal VR integration is based on [this setup guide] (https://dev.epicgames.com/community/learning/tutorials/3Vx6/unreal-engine-5-3-2-for-meta-quest-vr)
3. Grid system in Unity was created with help of Code Monkey's [tutorial] (https://www.youtube.com/watch?v=waEsGu--9P8&list=PLzDRvYVwl53uhO8yhqxcyjDImRjO9W722)
4. Optimisation tutorials: [Unity](https://www.youtube.com/watch?v=swQFRKlgL24), [Unreal] (https://www.youtube.com/watch?v=w3bgTzZuT48&t=40s) 

References:
* “Steam Hardware & Software Survey: February 2024.” Steam, 2024, store.steampowered.com/hwsurvey/Steam-Hardware-Software-Survey-Welcome-to-Steam. 
* “VR Headsets: Global XR (AR & VR) Headsets Market Share.” Counterpoint, www.counterpointresearch.com/insights/global-xr-ar-vr-headsets-market-share/. Accessed 13 Mar. 2024. 
* Zhang, Chen. “Investigation on motion sickness in virtual reality environment from the perspective of User Experience.” 2020 IEEE 3rd International Conference on Information Systems and Computer Aided Education (ICISCAE), 27 Sept. 2020, https://doi.org/10.1109/iciscae51034.2020.9236907.
