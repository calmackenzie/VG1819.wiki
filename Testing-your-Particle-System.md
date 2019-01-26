## Testing your Particle System

The easiest way to test your particle system is to add the following to `testinggrounds.json`
```
{
    "filename" : "debug_particle.json"
}
```
And then navigate to that file (`data/gameobject/debug_particle.json`).
```
{
    "name" : "debug_particle", 
    "components" : [
                {
			"name" : "ReloadObjectOnKeyPress",
			"key" : "E",
			"this_json_path" : "debug_particle.json"
                },
		{
			"name" : "PlayParticleSystemAtMouseClick",
			"offset" : [0,1,0]
		},
		{
			"name" : "K_ParticleSystem",
			"effectpath" : "data/particles/abilities/effects/burnExplosion.xml"
		},
		{
			"name" : "HaltParticleSystemAfterTime",
			"time" : 3.0,
			"stop" : false
		},
		{
			"name" : "DisableAfterTime",
			"time" : 5.0
		}
    ]
}
```
This gameobject plays its particle effect where you click the mouse.  You can press the key in `ReloadObjectOnKeyPress` (E) to reload the gameobject -- which reloads the particle system as well!
There are two extra components that are very useful on particle system gameobjects : `HaltParticleSystemAfterTime` and `DisableAfterTime`.  

`HaltParticleSystemAfterTime` can pause or stop the attached particle system after some amount of time since it is enabled.  This is useful to stop/pause continuous particle systems. `stop` indicates if the particle system should be stopped (true) or paused (false). Stopping the particle system stops it immediately, pause gives a fade-out effect.

`DisableAfterTime` disables the attached gameobject `time` after it has been enabled.  This is good for optimization as it removes the particle system from updating and removes it from the render queue. 