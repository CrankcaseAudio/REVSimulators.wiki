Welcome to the REVSimulators wiki!
## Programmers Guide

### Primary Inputs to REV Runtime
__EngineSimulationUpdateParams__
* Throttle: Float [0,1]: Throttle of the engine. 
* Gear: Int [1,5]: What gear is the car in. There's no neutral or reverse
* RPM: Float [0,1]: __Normalized__ engine RPM where 0 is Idle and 1 is Redline
* Velocity: Float [0, 150] : KPH or the car. Only utilized for off the line Clutch Modeling.
* Pitch Float [0.5, 1.9]: Default 1.0f : Repitch the engine
* EnableShifting : Bool Default: True: enable the up/down shifting effects of the car. When driving normally, keep these enable. Scenarios where you'd disable are A) Resetting the car, eg Teleporting to an apprupt stop. B) Crashing into a wall.

### Gear and RPM Relationship
REV's implementation has settled on the simplest expectations of any game engine it integrates with. Of particular importance is the GEAR and RPM values during up shifts and down shifts.

![](https://github.com/CrankcaseAudio/REVSimulators/blob/master/Docoumentation/Up%20Shift%20Patterns.jpg)
![](https://github.com/CrankcaseAudio/REVSimulators/blob/master/Docoumentation/Down%20Shift%20Pattern.jpg)
	
### Programmer tools
Included in this repo are
A) AI Physics :  A lot of times, the game has an AI car that is driving onscreen, but it drives crazy. You average out the values and feed them to REV with this component.
- Initialize with gear ratios, 
- Update with velocity, 
- Generate a Gear & RPM value to feed to REV.
- You should be able to infer Throttle from the change in the velocity being +/-. Smooth out or use a sticky on/off'latch' if even thats too noisy a signal.
- Example: Average the input throttle over 10 frames. If > 0.5f, send output throttle of 1.0f into REV. Lock that throttle at 1.0f for a minimum of 1 second. Then revaluate.
- This way the AI cars won't sound like they're tapping the throttle like maniacs.

b) Physics Simulator : This is what powers the REV.Tool driving simulator as well as the Wwise driving simulator.
- Initialize with Gear ratios/Car weight/torque, 
- Update with a Throttle/Brake value 
- generates RPM/Throttle/Gear/Velocity to feed to rev.

Example Values:
	Gear Ratios [3.50f, 2.0f, 1.40f, 1.0f, 0.70f]
	Weight = 900.0f;
    EngineTorque = 2500.0f;
	BreakingHorsePower = 6000.0f;

Additionally, there's engine_model_streamdata.csv which is a stream representing an ideal acceleration run of a car. 
This is useful for reference purposes.