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