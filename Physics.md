# Functionalities  
Functionalities in the Physics category are:  
  
* **Mass**  
This functionality can be used to specify the mass for an entity to make use of the physics.  
To use this functionality, make use of `MassComponent` and specify the mass for the intended entity. This component also stores the total force, acceleration and velocity of the entity.  
  
* **Gravity**  
This functionality can be used to specify whether the given entity will be affected by gravity or not.  
To use this functionality, make use of `GravityComponent`. You can also specify different gravitational acceleration values for different entities through this component but that is rarely needed. The default acceleration in this component is (0,-10,0).  
  
* **Impulse and Force**  
This functionality can be used to give an impulse or force to the specified entity.  
To use this functionality, make use of `CombatImpulseEvent` and `CombatForceEvent`. Trigger these events on the entity whenever you wish to apply impulse or force to the intended entity. The values of impulse/force are passed into the above events.  
  
* **Collision Exceptions**  
This functionality can be used to specify the exceptions(which are also entities) with which the intended entity won't collide.  
To use this functionality, make use of `CollisionExceptionsComponent`. This component stores all the exceptions that the entity won't collide with. To add an exception or a list of exceptions, use `AddCollisionExceptionEvent` instead of directly accessing `CollisionExceptionsComponent`. Same holds true for removing exception or a list of exceptions, in which case use `RemoveCollisionExceptionEvent`. To replace the current exceptions with a new exception or a list of exceptions, use `ReplaceCollisionExceptionEvent`.  
  
* **Friction**  
This functionality can be used to add friction to an entity. It differs from force because it will depend on the velocity of the entity and will become zero when the entity is at rest.  
To use this functionality, make use of `FrictionComponent`. Use this component to specify the maximum applicable friction and the velocity barrier above which the frictional force will be equal to maximum friction and won't increase further.  
  
PS : This functionality has only been introduced but not defined. But will be defined in near future. As of now it does nothing.  
  
# Misc  
This category/partition is also responsible to detect weapon and world collisions and also resolves tunneling. If you wish to change or adopt those particular functionalities for your own mod than check them in `CombatPhysicsSystem` class.