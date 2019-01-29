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
					"path" : "Universal Pfx/UnitDeathUPFX.json",
					"poolednumber" : 6
				},
				{
					"name" : "BurnExplosion",
					"path" : "Universal Pfx/BurnExplosionUPFX.json",
					"poolednumber" : 2
				}
			],
			"debug" : false
        }
    ]
}
```

Example of playing an effect through this system: 
```
UniversalPfx::getInstance()->playEffect(m_effectName, getTransform().getTranslation());
```

The system will simply take a pooled instance of the GameObject and enable it at the transform position.