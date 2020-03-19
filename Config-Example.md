    Contact Mitchell on the plugin page if you need help.
    Plugin page: http://bit.ly/1SMxY8S

    DO NOT CHANGE THIS UNDER ANY CIRCUMSTANCE (Will reset your config)
version: 14


    Configurations & Enabling/Disabling effects

    The prefix when the plugin send you a message.
Prefix: "&c[&bSuper Saiyan PL&c] "

    The amount of particles you want spawned in. (Default is 10)
Particle_Count: 10

    Remove their transformation when they teleport via command or plugin.
Teleportation_Removal: true

   This true or false the lightning effect when transforming.
Lightning_Effect: true

    This true or false the explosion effect when transforming
Explosion_Effect: true

    If the Explosion_Effect is set to "true", then you have the option to make blocks around you expload_normal when transforming. (Leave "0" if you just want the effect).
Explosion_Radious: 0

    This true or false the sound when transforming (Sound: Ghast Firing)
Sound_Effect: True

    Useful Links & Tools

    Chat Color Template: http://wiki.ess3.net/mc/

    Particle list (DON'T USE ANYTHING ELSE BUT THESE): flame, villager_happy, spell_instant, dragon_breath, redstone

    Setting for transformations

    [CommandName] This is what you will type after "/ssj " or "/kaioken ", transforming you into whatever you specified.

    [Desc] This is the name of the transformation in /ssj list, such as "Super Saiyan Rose".

    [DescBoost] This is the multiplier/boost that the transformation will give you. SPECIAL NOTE for DescBoost: It is actually a placebo and does not affect anything whatsoever. As of V11 it does not match with the potion effect linearly. Therefore, it doesn't matter.

    [Particle] Place the particles you want to use for your transformations here.

    [PrefixQuote] This goes before the -Turns (Transformation)- or -Kaioken x(transformation)-. Leave blank if you don't want to use it.

    [MiddleQuote] This announces what transformation you just did. I.E. "-Turns Super Saiyan 1-" or "-Kaioken attack x1-." Leave blank to disable this.

    [SuffixQuote] This goes after the Turns (Transformation) or Kaioken x(transformation). Leave blank if you don't want to use it.

    [Broadcast] If you want to broadcast the quote along with the player name that transformed, replace "false" with "true."

    [Cooldown] This is if you want to add a custome cooldown when exicuting a certain transformation (leave "0" to diable)

    [Kaioken_Cooldown] This is the time it takes for the kaioken transformation to wear off. (do not go negative) (Only for kaioken commands)

    [DamageOdds] Random damage taken when transforming. (0 - 5), (Leave "0" to false).

    [DamageTaken] How much damage it would take from you if the odds weren't in your favor. (and if DamageOdds is enabled) (0 - 10), (Leave "0" to false if you just want traits to be effected).

    [DamageTakenQuote] Quote when you transform wrong.

    [Traits] Under traits, if you don't want a trait to be multiplied, then leave "0." If you want to disable it, then put "false" where the "0" or number is.

    [Use Traits?] This is if you want to use certain traits for a certain transformation and vise versa.

    Adding new transformations

    In the following Transformation_List section, add new transformation that you want to add
    Then copy and paste something like Kaioken_x1 or Super_Saiyan_1 and rename it to your new transformation and
    modify it like the above.
    Note that the permission will be "ssj.<TRANSFORMATION NAME>"
    If your transformation is permanent, add it to SuperSaiyans and it will be available by /ssj, otherwise
    add it to Kaiokens and it will be temporary and accessible by /kaioken.

Transformation_List:

SuperSaiyans:

  - Super_Saiyan_1
  - Super_Saiyan_2
  - Super_Saiyan_3
  - Super_Saiyan_4
  - Super_Saiyan_5
  - False_Super_Saiyan
  - Ultimate_Super_Saiyan
  - Legendary_Super_Saiyan_1
  - Super_Saiyan_God
  - Super_Saiyan_Blue_1
  - Super_Saiyan_Blue_2
  - Super_Saiyan_Rose_1
  - Potential_Unleashed
  - Super_Saiyan_Rage

Kaiokens:

  - Kaioken_x1
  - Kaioken_x2
  - Kaioken_x3
  - Kaioken_x4
  - Kaioken_x20
  - Kaioken_x30
  - Kaioken_x40
  - Kaioken_x50
  - Kaioken_x100
  - Super_Kaioken
  - Kaioken_Super_Saiyan_Blue_1_x10
  

Base_Form:

 PrefixQuote: "&6Looks like I don't need to transform after all..."

 MiddleQuote: "&6-Goes into base form-"

 SuffixQuote: ""

 Broadcast: false

Kaioken_x1:

 CommandName: "x1"

 Desc: "Kaioken Transformation"

 Particle: "redstone"

 DescBoost: "+100"

 PrefixQuote: "&6Kaioken!"

 MiddleQuote: "&6-Kaioken Attack x1-"

 SuffixQuote: ""

 Broadcast: false

 Cooldown: 30

 DamageOdds: 10

 DamageTaken: 10

 DamageTakenQuote: "&cI really botched this one huh?"

 Kaioken_Cooldown: 20

 Traits:

     Please do not add negative numbers to traits!

  DAMAGE_RESISTANCE: 1

  FAST_DIGGING: 1

  FIRE_RESISTANCE: 1

  HEAL: 1

  INCREASE_DAMAGE: 1

  JUMP: 1

  REGENERATION: 1

  SATURATION: 1

  SPEED: 1

  HEALTH_BOOST: 1

 Use_Traits?:

  DAMAGE_RESISTANCE: true

  FAST_DIGGING: true

  FIRE_RESISTANCE: true

  HEAL: true

  INCREASE_DAMAGE: true

  JUMP: true

  REGENERATION: true

  SATURATION: true

  SPEED: true

  HEALTH_BOOST: true
  
Super_Saiyan_1:
 
CommandName: "1" Desc: "Super Saiyan 1"
 
DescBoost: "x50"

 Particle: "flame"

 PrefixQuote: "&6DARN YOU FRIEZA! NOW I'M MAAAAAD!"

 MiddleQuote: "&6-Turns Super Saiyan 1-"

 SuffixQuote: ""

 Broadcast: false

 Cooldown: 30

 DamageOdds: 10

 DamageTaken: 15

 DamageTakenQuote: "&cI really botched this one huh?"

 Traits:

     Please do not add negative numbers to traits!

  DAMAGE_RESISTANCE: 1

  FAST_DIGGING: 5

  FIRE_RESISTANCE: 5

  HEAL: 5

  INCREASE_DAMAGE: 1

  JUMP: 5

  REGENERATION: 5

  SATURATION: 5

  SPEED: 5

  HEALTH_BOOST: 1

 Use_Traits?:

  DAMAGE_RESISTANCE: true

  FAST_DIGGING: true

  FIRE_RESISTANCE: true

  HEAL: true

  INCREASE_DAMAGE: true

  JUMP: true

  REGENERATION: true

  SATURATION: true

  SPEED: true

  HEALTH_BOOST: true