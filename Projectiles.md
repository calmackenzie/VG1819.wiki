## Projectiles
The projectile system is controlled by `ProjectileManager`.
ProjectileManager loads in a list of ability names and GameObjects to be used as their projectiles.
This list is found : `data/unit_projectileList.txt`. 
```
// Name in ability macro, json file, speed
Shoot,projectiles/projectile_arrow.json, 6
Burn,projectiles/projectile_fireball.json, 5
```
The "Shoot" ability uses the GameObject defined by `data/gameobject/projectiles/projectile_arrow.json`, and travels at a speed of "6". 
Here is the GameObject's json
```
{
    "name" : "arrow projectile",
    "components" : [
        {
            "name" : "SimpleQuadRenderable",
            "texture" : "textures/projectiles/Arrow.gif",
			"upright" : true
        },
        {
            "name" : "LerpController"
        }
    ]
}
```
The only requirement for a projectile is to have a `LerpController` component. 
The projectile is created at the firing unit's origin and travels to the attacked unit.  It is disabled and enabled by the ProjectileManager, as well as rotated to match the direction it is fired. 
Any textures used as projectiles should be oriented facing up:

![](https://i.imgur.com/yzxiKOR.gif)

You can add a particle effect to the end of your projectile by adding a `ProjectileParticleSystemHelper` component, like so:
```
{
    "name" : "ProjectileParticleSystemHelper",
    "effect" : "BurnExplosion"
}
```
This component plays an effect from the UniversalPFX system (learn more here: [click me!](https://github.com/calmackenzie/VG1819/wiki/Universal-PFX-System)) when it reaches its destination (the component is disabled).

### Adding a new projectile

Currently, only single target damage abilities are supported. 

1. Add your GameObject to the projectile file list, mentioned at the top of this article
2. Navigate to `Ability.h`
3. Find the ability you want to add a projectile to.
4. Navigate to where `int effect(AbilityInfoPackage* p_info)` is defined
5. Change `singleTargetDamage(p_info);` to `singleTargetDamage(p_info, true);`

You are done.
