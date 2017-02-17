The Animator Meta is great for when you want to use the same animations for multiple objects. Think of it as prefabs, but for animations. This is pretty much using the same system as Unity's animation. You can also reduce the memory overhead when using Animator Meta for lots of objects instantiated.

### Things To Consider
* When using Animator Meta, be aware that the tracks use the name and hierarchy path to determine what object to target.  If you change the hierarchy path or name of the object, you will need to do this for all other objects that share the animation.

### Example Steps To Create an Animator Meta:
1. Create a new Animator component to any object in the scene.
2. Add a child to that object with the animator.  Example: a Cube.
3. Add another child, perhaps under cube.  Example: Cube->Capsule.

As an example, I have something like this:
