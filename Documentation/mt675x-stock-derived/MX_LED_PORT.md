# Meizu notification LED interface

The optional MEIZU_MX_LED_LEGACY configuration enumerates the own mx-led
PMIC ISINK0 node without changing existing LED indices. It accepts decimal
boolean writes to mx-led/blink. Both legacy HALs open this attribute O_RDWR;
reads return EOPNOTSUPP because no stock readback contract is available.

On U10/MT6353 the breathing selection and PMIC writes share leds_pmic_mutex.
Queued ISINK0 brightness writes preserve the selected breathing mode. Nonzero
brightness enables that sink only while breathing is selected; the ordinary
non-factory false branch disables it, matching the own stock control path.
The explicit blink transition drains earlier mx brightness work and updates
its cached brightness. Existing symbolic PMIC fields use the own stock field
sequence. No GPIO mapping or factory controls are introduced.

On U20/MT6351 a true write selects the existing LED blink backend with fixed
984 ms on/off periods and zero rise/fall durations. False removes the trigger,
stops software blinking and requests brightness off, avoiding the LED core's
zero-delay default period. Per-mx registration failures preserve the previously
registered LCD and other LEDs. Invalid node mode or sink selection is rejected.
