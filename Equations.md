# Equations

Magic uses [exp4j](https://www.objecthunter.net/exp4j/) in a few places to allow you to specify parameters in terms of equations. 

See here for a list of builtin functions: https://www.objecthunter.net/exp4j/#Built-in_functions

In addition, Magic adds a rand(min,max) function for randomizing values.

Equations can be used in the EquationEffect for custom effects, CustomProjectile to control projectile paths, ArmorStandProjectile to control armor stand limbs, and spell parameters.

Attributes can be used in equations.

To use equations in "amount" parameters, you need to use ceil function
Example:
`heal:
    icon: diamond_axe:45
    icon_disabled: diamond_hoe:45
    icon_url: http://textures.minecraft.net/texture/6b7da98ef45cf45185d21d61f5fa3d5966a3ee52273620a6e4dfd54cf99dbc
    category: light
    upgrade_required_path: student
    upgrade_required_casts: 50
    worth: 300
    earns_sp: 2
    actions:
        cast:
        - class: Repeat
          actions:
          - class: Delay
          - class: Heal
    effects:
        cast:
        - class: EffectSingle
          sound: magic.shimmer
          effectlib:
            class: ConeEffect
            iterations: 5
            lengthGrow: .12
            particle: heart
        - class: EffectSingle
          sound: magic.shimmer
          location: target
          target_offset: 0,-2,0
          effectlib:
            class: WarpEffect
            duration: $total_duration
            period: 2
            particle: heart
            particles: 7
            iterations: 40
            radius: 1
        - class: EffectSingle
          target_offset: 0,-1.5,0
          effectlib:
            class: LineEffect
            particle: heart
            duration: 5000
            particles: 10
            period: 5
        cast_self:
        - class: EffectSingle
          sound: magic.shimmer
          location: target
          target_offset: 0,-2,0
          effectlib:
            class: WarpEffect
            duration: $total_duration
            period: 2
            particle: heart
            particles: 7
            iterations: 40
            radius: 1
        cast_finish:
        -  class: EffectSingle
           custom_sound: magic.shimmer_quiet
           sound_pitch: 5
           location: origin
           effectlib:
             class: AnimatedBall
             duration: 200
             particle: heart
             size: 3
    parameters:
        cancel_on_damage: 0.5
        cancel_on_cast_other: true
        delay: 500
        repeat: 10
        total_duration: 5000
        target_type: LivingEntity
        target: any_entity
        allow_max_range: false
        range: 5
        cooldown: 20000
        bypass_pvp: true
        bypass_friendly_fire: true
        only_friendly: true
        hitbox: true
        amount: "rand(ceil(5/2),ceil(10/3))"
    costs:
        mana: 50`


TODO: Examples!