By default, NinjaLAMP sends its status as a simple TSV by serial communication. The output logic is implemented as a very simple series or Arduino's `Serial.print()` and `Serial.println()` functions.

```
  Serial.print(core.getAirTemp());
  Serial.print("\t");
  Serial.print(core.getWellTemp());
#ifdef ENABLE_SAMPLE_TEMP_SIMULATION
  Serial.print("\t");
  Serial.print(core.getEstimatedSampleTemp());
  Serial.print("\t");
  Serial.print(core.getTempSetpoint());
  Serial.print("\t");
  Serial.print(core.getTargetTemp());
#endif /* ENABLE_SAMPLE_TEMP_SIMULATION */
  Serial.println("");
```

You can customize the output by modifying these lines. If you need to use other interfaces such as LCD or WiFi, you can replace them with your custom implementation. The getter functions of NinjaLAMPCore are useful to obtain current status.

```
    double getWellTemp(); /* Well temperature (Celsius) */
    double getAirTemp(); /* Air temperature (Celsius) */
    double getEstimatedSampleTemp(); /* Estimated temperature (Celsius) */
    double getTargetTemp(); /* Target temperature (Celsius) */
    double getTempSetpoint(); /* Setpoint of well temperature (Celsius) */
    unsigned long getTotalElapsedTime(); /* Total elapsed time from the start of the device (msec) */
    unsigned long getStageElapsedTime(); /* Elapsed time since the temperature reached the target (msec) */
```

## Example : Status LED (Heating, cooling or holding)
In this example, a status LED is added to the device. It blinks while the well is heating or cooling and keeps lit while it's holding. 

1. Connect a LED to an unused pin.
2. Define the pin (In the example below, LED is connected to Arduino's D9 pin.)
```
#define STATUS_LED 9
```
3. Set the pin mode. Add the line below to the `setup` function in `NinjaLAMP_Arduino.ino`.
```
pinMode(STATUS_LED, OUTPUT);
```
4. Define an `bool` value outside functions.
```
bool ledOn = false;
```
5. Add LED control just below the line `core.loop();`.
```
if (core.getStageElapsedTime() > 0) {
  // Holding
  digitalWrite(STATUS_LED, HIGH);
} else {
  // Ramping
  if (ledOn)
    digitalWrite(STATUS_LED, HIGH);
  else
    digitalWrite(STATUS_LED, LOW);
}
ledOn = !ledOn; // Invert the value of ledOn
```

# Example : "Finished" LED
In this example, a LED is added to inform you if the experiment is finished.

1. Connect a LED to an unused pin.
2. Define the pin (In the example below, LED is connected to Arduino's D10 pin.)
```
#define FINISHED_LED 10
```
3. Set the pin mode. Add the line below to the `setup` function in `NinjaLAMP_Arduino.ino`.
```
pinMode(FINISHED_LED, OUTPUT);
```
4. Add LED control just below the line `core.loop();`.
```
if (core.getStageElapsedTime() > 0) {
  // Holding
  digitalWrite(STATUS_LED, HIGH);
} else {
  // Ramping
  if (ledOn)
    digitalWrite(STATUS_LED, HIGH);
  else
    digitalWrite(STATUS_LED, LOW);
}
ledOn = !ledOn; // Invert the value of ledOn
```