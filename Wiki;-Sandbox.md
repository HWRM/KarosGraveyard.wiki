Testing

bings was here!

.obj -> .dae -> .hod

### proposed hypothetical sample
Kushan Interceptor with engine subsystem, gun and missile weapons, and custom code.
- `data\ship\kus_interceptor\kus_interceptor.ship`
   - `data\weapon\hw1_interceptor.wepn`
     - `data\scripts\weaponfire\kinetic_mass\kinetic_mass.wf`
       - `data\art\fx\kinetic_mass_bullet.lua`
   - `data\weapon\kus_missilelauncher\kus_missilelauncher.wepn`
     - `data\missile\kus_missile\kus_missile.miss`
       - `data\sound\sfx\ship\hiigaran\nonmilitary\engines\htorpedoeng.lua`
     - `data\missile\kus_missile\kus_missile.events`
     - `data\missile\kus_missile\kus_missile.hod`
  - `data\subsystem\kus_interceptorengine\kus_interceptorengine.subs`
  - `data\subsystem\kus_interceptorengine\kus_interceptorengine.events`
  - `data\subsystem\kus_interceptorengine\kus_interceptorengine.hod`
  - `data\sound\sfx\ship\hiigaran\carrier\engines\hdestroyereng.lua`
- `data\ship\kus_interceptor\kus_interceptor.events`
   - `data\art\fx\death_generic_fighter.lua`
 - `data\ship\kus_interceptor\kus_interceptor.hod`
- `data\ship\kus_interceptor\kus_interceptor.lua`

***

- data\ship\kus_assaultfrigate.ship
  - data\weapon\kus_assaultbomb.wepn
    - data\scripts\weaponfire\dread_bomb\dread_bomb.wf
      - data\art\fx\plasma_hit_spray_dread.lua
        - data\art\fx\plasma_hit_spray2_dread.lua
          - data\art\fx\plasma_explosion_combo_dread.lua
            - data\art\fx\plasma_burn_ring4.lua
              - data\art\fx\plasma_burn_ring_facing.lua

- data\ship\kus_assaultfrigate.events
  - data\art\fx\dmg_cloud_explosion_large_nodebris.lua
    - data\art\fx\dmg_flare_spray_missle.lua
      - data\art\fx\dmg_flare_ring_torpedo.lua
        - data\art\fx\flare_orange.tga

- data\weapon: ben_deadlyassion
  - data\scripts\weaponfire\kus_ionbeam\kus_ionbeam.wf  
    - data\art\fx\ion_dmg_ring_spray_kpr.lua  
      - data\art\fx\ion_dmg_ring_ring_kpr.lua  
      - data\art\fx\ion_dmg_smoke_spray.lua  




