# Astro Composer Manual

## Introduction

In Astro Composer, everything is an orbit. Even objects that don't move.
You're able to change the orbit parameters as you wish, such as the semi
major axis, period, or inclination. However, to create realistic systems,
there are several constraints you can apply to set the behavior of orbits
according to the laws of physics.

### Example: Creating a star.

Start by deleting the default solar system by pressing "Delete All". Then,
click on "Create Body". Select the "Sun" template (keep in mind that it
doesn't matter which template you choose, you can change all its properties), then click on "Centered", this
will place the new object at the Origin, the center of the 3D space. (The
object still has an orbit, it just has a radius of 0) Type a new name for the object and press Ok.

Now an object with the same properties as the sun will appear at the center.
You can press "Zoom to fit" to take a closer look.

## Orbital Parameters

Everything in Astro Composer has an orbit. The object that we just created has a semi major axis of zero. By default, all objects orbit the Origin. In the editor menu, under Orbital Elements, change the Semi major axis, you will see that the star will start orbiting the Origin.

Here's a brief description of the orbital parameters:

* **Semi major axis:** Average distance to the orbit's focus (the point that the object is orbiting)
* **Orbital period:** The amount of time if takes for the object to complete a full orbit.
* **Eccentricity:** How much the orbit deviates from a perfect circle. 0 means a perfect circle, and 1 means a parabolic orbit. The rest of values are ellipses (Currently Astro Composer doesn't support eccentricities higher than 1)
* **Mean Anomaly:** Defines the position of an object around the orbit at a given time (in this case the epoch or t = 0)
* **Argument of periapsis:** Angle between the X axis and the periapsis (closest point) of the orbit.
* **Inclination:** Angle between the orbit plane and the XY plane.
* **Longitude of the ascending node:** Angle between the X axis and the point where the orbit goes above the XY plane.

Specifically, the software rotates the orbit on the Z axis (argument of peripasis), then on the X axis (inclination), and the Z axis once again (longitude of the ascending node).

## Physical properties

You can also specify properties of the orbiting objects, such as mass, radius, axial tilt, and rotation period. The object is assumed to be spherical and of uniform mass. Astro Composer will calculate its surface gravity and density for you.

Note: The axial tilt is relative to the orbit plane.

## Orbits within orbits (parents)

By default, objects will orbit the Origin, or coordinates (0,0,0). If you want a body to orbit a body that is also orbiting (for example, a sun-planet-moon system) you have to change the object's parent, this will change the object's origin to the parent's position.

For example, to make a space station orbit a moon that orbits a planet that orbits a sun, the parent chain would be:

1. Sun (parent: None (origin))
2. Planet (parent: Sun)
3. Moon (parent: Planet)
4. Space Station (parent: Moon)

Setting an object's parent to itself will make it orbit the origin.

## Kepler's Laws

Astro Composer lets you change the orbital distance and period independently. However, real life doesn't work like that. Kepler's third Law relates
an orbit's period to its distance. The program can calculate this automatically, given one of the two values, semi major axis or orbital period.
To do this, **the body must have a parent with a specified mass.**

Under "Orbital Elements", the "Keplerize" option lets you adjust freely both values, or constrain them.

## Saving/Loading

You can save your created system as a JSON file that you can edit with any text editor. The same file can be loaded later.

## Units

By default, three sets of units exist:

* **Distance:** AU, km, m
* **Time:** y, d, h, s
* **Mass:** sol, jupiter, earth, kg

Units can be defined or added by editing the system's JSON file. In a future update an interface will be added to change and add more units.

## FAQ

1. **Can this program simulate n-body physics? It can't.** Astro Composer
assumes that the orbits are stable and won't simulate perturbations or
collisions. If you want to verify the stability of a planetary system,
there are many programs out there that can simulate n-body physics.