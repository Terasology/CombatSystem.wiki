# Functionalities  
Functionalities in the Weapon Features category are:  
  
* **Launch Entity**  
This functionality can be used to launch an entity at a given impulse from the intended entity.
To use this functionality, make use of `LaunchEntityComponent`. The prefab and impulse are specified in this component. Another boolean variable named 'primaryAttack' specifies whether the given functionality is a primary attack of the weapon or not.   
  
* **Melee Attack**  
This functionality can be used to launch a melee attack from the intended entity with specified range.
To use this functionality, make use of `MeleeComponent`. The range of the melee attack is specified in this component. Another boolean variable named 'primaryAttack' specifies whether the given functionality is a primary attack of the weapon or not.  
  
* **Sticking**  
This functionality can be used to stick to another entity.
To use this functionality, make use of `StickComponent`. The target that the entity stuck to can be accessed through this component. `StickEvent` can also be used to stick to a target specified in the event instead of only during collision.  
  
# Misc  
