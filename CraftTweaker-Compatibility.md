 ### IPlayer Expansion

| Getter | Return Type | Setter | Parameter Type | Description |
| :----:| :----: | :----: | :----: | :---- |
| getSanity | double | setSanity | double | |
| getCourage| double | setCourage| double | |
| getTemperature| double | setTemperature| double | Temperature mechanism for the season |
| getParasitic| double | setParasitic| double | Infection mechanism is not enabled yet |
| getEvolutionPhase| int| setEvolutionPhase| int| Evolution Phase|
| getCooldown| int| setCooldown| int| Evolution points Cooldown |
| getEvoPoint| int| addEvoPoint| int| |

Simple example:

```java
import crafttweaker.events.IEventManager;
import com.overlast.crafttweaker.TweakManager;
 
events.onPlayerLoggedIn(function(event as crafttweaker.event.PlayerLoggedInEvent) {
    print("Sanity:"+TweakManager.getSanity(event.player)+" Courage:"+TweakManager.getCourage(event.player));
    TweakManager.setSanity(event.player,50);
    TweakManager.setCourage(event.player,50);
    print("Sanity:"+TweakManager.getSanity(event.player)+" Courage:"+TweakManager.getCourage(event.player));
 
    print("Evolution Phase: "+TweakManager.getEvolutionPhase(event.player)+" Points:"+TweakManager.getEvoPoint(event.player)+" Cooldown:"+TweakManager.getCooldown(event.player));
    TweakManager.setEvolutionPhase(event.player,3);
    TweakManager.addEvoPoint(event.player,100);
    TweakManager.setCooldown(event.player,100);
    print("Evolution Phase: "+TweakManager.getEvolutionPhase(event.player)+" Points:"+TweakManager.getEvoPoint(event.player)+" Cooldown:"+TweakManager.getCooldown(event.player));
});

```

