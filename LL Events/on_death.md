# [Event](events): on_death(){ ; }
![Unimplemented](https://github.com/Mobius-Team/YEngineWiki/blob/main/Img/LSLKey/Unimplemented.png)
Triggered on all worn attachments when the wearing avatar's health reaches 0.

## Caveats
* This event is not supported by NGC / OpenSimulator (YEngine).

## Examples
### Example 1
```LSL
default
{
    on_death()
    {
        llSay(0, "Faster, faster, Bambi! Don't look back! Keep running! KEEP RUNNING!");
    }
}
```

## See Also
### Functions
* [[llDetectedDamage]]
* [[llAdjustDamage]]
* [[llDamage]]
### Events
* [[on_damage]]
* [[final_damage]]
