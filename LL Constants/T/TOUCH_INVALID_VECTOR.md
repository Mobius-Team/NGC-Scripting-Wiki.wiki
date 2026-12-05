# [Constant](constants): [[vector]] TOUCH_INVALID_VECTOR = \<0.0, 0.0, 0.0>;
Value returned by [[llDetectedTouchPos]], [[llDetectedTouchNormal]], and [[llDetectedTouchBinormal]] when the touch position is not valid.

|  |  |
| :---: | :---- |
| Type | [[vector]] |
| Value | `<0.0, 0.0, 0.0>` |
| Used with | [[llDetectedTouchBinormal]], [[llDetectedTouchNormal]], [[llDetectedTouchPos]] |

## Caveats
* For [[llDetectedTouchPos]], `<0.0, 0.0, 0.0>` may be a valid value so it is possible to get a false negative in this rare situation.

## Notes
* Is treated like [[FALSE]] in conditionals.

## See Also
### Functions
* [[llDetectedTouchPos]]
* [[llDetectedTouchNormal]]
* [[llDetectedTouchBinormal]]
