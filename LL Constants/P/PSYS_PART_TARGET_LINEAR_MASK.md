# [Constant](constants): [[integer]] PSYS_PART_TARGET_LINEAR_MASK = 0x80;
Particle flag causing emitted particles to move in a straight, evenly-spaced line toward the [[PSYS_SRC_TARGET_KEY]] target. Ignores non-DROP patterns, radius, burst speeds, angles, omega, acceleration, and wind. Combining with bounce while target is below emitter deflects particles upward.

|  |  |
| :---: | :---- |
| Type | [[integer]] |
| Value | `0x80` (128) |
