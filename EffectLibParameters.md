EffectLib effects can be used via an "effectlib" block. The only required parameter in this block is "class", referring to an EffectLib class.

You can use the "fxdemo" spell in-game to preview all of the available effects, or just browse through the [doxygen documentation](http://jenkins.elmakers.com/job/EffectLib/doxygen/namespacede_1_1slikey_1_1effectlib_1_1effect.html).


Please check out the [Reference Manual](http://mine.elmakers.com/reference/#effectlib) for a list of all EffectLib effects and parameters!

The list below is incomplete and out of date.

Each effect has its own set of parameters. There are a few common ones:

# Common parameters
| Name             | Values         | Description
|------------------|----------------|-----------------
| class            | Effect Class   | The [EffectLib class name](https://github.com/Slikey/EffectLib/tree/master/src/main/java/de/slikey/effectlib/effect) to use. The "Effect" portion may be omitted.
| duration         | Milliseconds   | How long this effect should last
| period           | #Ticks         | How often this effect should run (1 = every tick)
| iterations       | Count          | How many times this effect should run. Controlled automatically by duration/period
| type             | repeating, instant, delayed | The type of effect - most default to repeating
| delay            | #Ticks         | How long to delay before playing the effect

## Examples
```
   effects:
      cast:
      - location: target
        effectlib:
          class: AnimatedBall
          duration: 5000
```

## Specific Effect Parameters

You will have to browse the [source code](https://github.com/Slikey/EffectLib/tree/master/src/main/java/de/slikey/effectlib/effect)or [doxygen docs](http://jenkins.elmakers.com/job/EffectLib/doxygen/namespacede_1_1slikey_1_1effectlib_1_1effect.html) for now to see individual effect parameters. It is pretty well documented there.