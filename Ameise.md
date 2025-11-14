The Ameise is the eye of the Legion.
A weak but fast recon unit. 

If it detects any visible unit and add them to the [Legion Network](https://github.com/Taliayaya/Project-86/wiki/Legion-Network)

At first it patrols along a path. If it has any target in range, it switches to attack mode.

During attack mode, it selects a target based on criterias:

- The distance
- The angle
- The priority

> Priority is computed with the score of the target: its importance (Scavenger vs Juggernaut. How many kills, how long it survived, etc.)
This helps to determine which unit should be attacked.

After selecting a target, it tries to shoot at it for the next `5` seconds



