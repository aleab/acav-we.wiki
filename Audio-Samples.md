### <u>Correct Samples</u>
> Should I have this enabled? What is it?

Yes, keep it enabled.  
An explanation of what it does is available [here](https://steamcommunity.com/sharedfiles/filedetails/?id=837435817) (scroll down to _"Calibrating&nbsp;the&nbsp;data"_).


### <u>Scale Function</u>
> 😖 WTF‽ Maths? REEEE<sub>E<sub>E<sub>E<sub>E<sub>E</sub></sub></sub></sub></sub>

Yep. Keep the default value; it's the one that looks the best.


### <u>Smoothing</u>
`samples`: an array of audio *values* for a given point in time; they are represented by e.g. the 128 bars of the visualizer.
- **Temporal Smoothing**  
  It averages the values of the current samples with the values of previous/old samples. In other contexts this is also known as _motion blur_.  
  This is pretty much required to be a value `> 0`, otherwise it may look like the visualizer is updating too frequently.  
  The suggested range of values is `[30...60]`.
- **Spatial Smoothing**  
  It averages the value of a sample with the values of its neighbours. The effect of this is also known as _blur_.  

#### Example of spatial smoothing
| Spatial Smoothing = 0 | Spatial Smoothing = 100 |
|:---------------------:|:-----------------------:|
| ![Spatial Smoothing = 0](https://i.vgy.me/i6Dfmr.png) | ![Spatial Smoothing = 100](https://i.vgy.me/IdE4Z5.png) |
