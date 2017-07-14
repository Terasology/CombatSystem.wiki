# Functionalities  
Functionalities in the Hurting category are:  
  
* **Hurting**  
This functionality can be used to hurt any entity that has `HealthComponent` with the specified amount and damage type.  
To use this functionality, make use of `HurtingComponent`. The `HurtingComponent` in a weapon will specify the amount and damage type that is to be inflicted on the target entity. Trigger the `HurtEvent` on the weapon whenever you wish to damage another entity, with the other entity/target info added to the `HurtEvent`.  
  
* **Random Damage**  
This functionality can be used to hurt any entity that has `HealthComponent` with the a random amount of damage that is within the specified range.  
To use this functionality, make use of `RandomDamageComponent`. This component in a weapon will specify the range between which the random damage amount is chosen. Trigger the `HurtEvent` on the weapon whenever you wish to damage another entity, with the other entity/target info added to the `HurtEvent`. Note that `HurtingComponent` is necessary for the damage to be inflicted as the chosen amount of damage is stored in the `HurtingComponent` with the initially specified damage type.  
  
* **Critical Damage**  
This functionality can be used to hurt any entity that has `HealthComponent` with the a specified amount of damage with a chance to critically damage the target.  
To use this functionality, make use of `CritDamageComponent`. This component in a weapon will specify the chance for critical damage in percentage and a factor to which the original damage amount will be scaled to. Default for this factor is 2(during critical damage, the amount of damage will double) but it can be changed. Trigger the `HurtEvent` on the weapon whenever you wish to damage another entity, with the other entity/target info added to the `HurtEvent`. Note that `HurtingComponent` is necessary for the damage to be inflicted as the original amount of damage is stored in the `HurtingComponent` with the initially specified damage type.  
  
# Misc  
  