# Related
[Testing your particle system](https://github.com/calmackenzie/VG1819/wiki/Testing-your-Particle-System)

[Universal PFX](https://github.com/calmackenzie/VG1819/wiki/Universal-PFX-System)

## Making Particle Systems
The particle system component is called `K_ParticleSystem`.  It simply takes in a path to an effect, and wraps around the particle system I made for Graphics.

Classes related to particles can be found in `puppy/particles`.  The most important file is `Emitter.cpp`.

Recall that particles are made up of Effects, emitters, and affectors.  Effects contain emitters, emitters spew out particles, and these particles are defined by affectors. 

### Effects

Lets take a look at the XML of an effect. This is the xml foor the death effect (`data/particles/universal/effects/deathEffect.xml`). 
```
<Effect>
	<Emitter path = "data/particles/universal/emitters/arcaneBlastEmitter.xml" x="0" y="-0.5" z="-0.5"/>
	<Emitter path = "data/particles/universal/emitters/arcaneSmokeEmitter.xml" x="0" y="0" z="-0.5"/>
</Effect>
```
You add emitters by adding an emitter line.  The `path` property is the path to the emitter XML. `x`, `y`, and `z` are offsets from the effect.  I.e. the `arcaneBlastEmitter` is down by -0.5 and back by -0.5 from the effect's origin (transform position), but the `arcaneSmokeEmitter` is just back by -0.5. 

### Emitters

Emitter XML is where the important stuff is. Let's walk through an emitter using the arcaneSmokeEmitter from the death effect used earlier.
```
<Emitter>
	<SpawnProperties>
		<color random="false" r="0.66" g="0.6" b="0.7" />
		<velocity random="true" min="1" max="2" />
		<offset x="0" y="0" z="0" type="disc" radius="1"/>
		<direction mode="up"/>
		<maxParticles numParticles="10" />
		<lifetime random="true" min="1" max="2"/>
		<burst isBurst="true" repeat="false" />
	</SpawnProperties>
	
	<Affectors>
		<path isPreset="true" type="direction" scalar="1"/>
		<fadeChange mode="over_life" start="1.0" end="0.0" />
		<sizeChange mode="over_life" startX="0.33" startY="0.33" endX="1.0" endY="1.0" />
		<acceleration mode="over_life" accel="0.2" />
	</Affectors>
	
	<Misc path="textures/particles/smoke.tga" spawnRate="0.0"/>
</Emitter>
```
Emitters in puppy are composed of 2 parts, `SpawnProperties` and `Affectors`.  SpawnProperties are things that are set on the particle's spawn, and affectors modify the particle over its life.

For a full list of spawn properties and affectors, look into `Emitter.cpp` and scroll down to `void Emitter::refreshXML()` (line 77 as of writing this).

Each affector / spawn property has its own parameters, so you have to check what they are in the above file.

Important spawn affectors that you must have are : maxParticles, and lifetime. You will probably also want a velocity and offset spawn property as well. 

The only truly important affector is the "path" affector.  The path affector can define how a particle moves over its lifetime. Currently the only way to move a particle with the Path affector is through its direction * velocity, or through custom equations.

**I encourage you to make your own affectors!!!!**

Making a new affector is really easy! Create a new class, extend Affector and override `virtual void apply(std::list<Particle*>& p_toApply, float p_delta)`.  Then put the loading of your affector in `Emitter.cpp` like the other affectors.

If you need to add new properties (maybe gravity?) to the particle struct that is fine. Just make sure to reset the value of your new property when the particle is recycled (see top of `Emitter::update()`).

Lastly, set the texture and the spawn rate (not important if it is in burst mode) in the "misc" node
```
<Misc path="textures/particles/smoke.tga" spawnRate="0.0"/>
```

### How particles are drawn
Particles are placed in the world by their center point. The "color tint" property ADDS the colour onto the particle -- so make sure the texture is black or dark if you are using this. 