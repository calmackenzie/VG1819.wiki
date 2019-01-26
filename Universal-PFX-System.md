## Universal PFX System
UniversalPFX is simply a manager for pooled particle systems.
It currently contains the particle systems used for unit death and the explosion for the pyromancer's burn.

Check out the gameobject `data/gameobjects/UniversalPfx.txt`.
```
{
    "name" : "UniversalPFX", 
    "components" : [
        {
			"name" : "UniversalPfx",
			"effects" : [
				{
					"name" : "UnitDeath",
					"path" : "data/particles/universal/effects/deathEffect.xml",
					"poolednumber" : 6
				},
				{
					"name" : "BurnExplosion",
					"path" : "data/particles/abilities/effects/burnExplosion.xml",
					"poolednumber" : 2
				}
			],
			"debug" : false
        }
    ]
}
```
Currently, if the particle system is a continuous system it will just play forever. This can be changed really easily -- just @Callum to fix it and give me a couple of hours.

Example of playing an effect through this system: 
```
UniversalPfx::getInstance()->playEffect(m_effectName, getTransform().getTranslation());
```