# Chapter 123 - Use Android Sensors

Android devices may expose motion, position, and environmental sensors such as an accelerometer, gyroscope, rotation vector, or light sensor. Sensor data changes frequently, so apps should collect only what a feature needs, for only as long as it needs it.

## Find available sensors

Hardware varies across devices. Ask `SensorManager` for the sensor type your feature needs and handle the case where it is unavailable. Prefer a default sensor when the feature can use the system-selected implementation.

```kotlin
val sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

if (accelerometer == null) {
    showFeatureUnavailableMessage()
}
```

Do not infer sensor availability from a device name or model. Check the capability directly and keep a useful fallback.

## Register and unregister listeners

Register a `SensorEventListener` when the feature becomes active and unregister it when the screen no longer needs updates. High sampling rates can increase battery use and create unnecessary work. Choose a rate that fits the feature, and avoid blocking in the callback.

```kotlin
class MotionActivity : AppCompatActivity(), SensorEventListener {
    private lateinit var manager: SensorManager
    private var accelerometer: Sensor? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        manager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
        accelerometer = manager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)
    }

    override fun onResume() {
        super.onResume()
        accelerometer?.let {
            manager.registerListener(this, it, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    override fun onPause() {
        manager.unregisterListener(this)
        super.onPause()
    }

    override fun onSensorChanged(event: SensorEvent) {
        if (event.sensor.type == Sensor.TYPE_ACCELEROMETER) {
            val x = event.values[0]
            val y = event.values[1]
            val z = event.values[2]
            updateMotionSummary(x, y, z)
        }
    }

    override fun onAccuracyChanged(sensor: Sensor, accuracy: Int) = Unit
}
```

The sensor event values are measurements in a device coordinate system. Their meaning changes as the device rotates. Transform or interpret axes appropriately for the feature instead of assuming that an axis always means screen-left or screen-up.

## Understand noisy measurements

Real sensors contain noise and may drift. A common low-pass filter smooths rapid changes, but smoothing adds delay. Choose filtering based on the task: a game may need fast response, while a slow activity summary may tolerate stronger smoothing. Use timestamps when calculating rates or durations rather than assuming callbacks arrive at a fixed interval.

The accelerometer includes gravity. If the feature needs motion without gravity, use a suitable sensor or a documented filtering approach. Do not directly compare raw values across different sensor hardware without understanding calibration and units.

## Respect privacy and background limits

Motion and environmental data can reveal behavior. Explain the feature, avoid collecting unrelated sensor streams, and avoid saving raw samples unless necessary. Stop collection when the user leaves the feature. Background sensing must fit Android background execution rules and the user's expectations.

## Questions with answers

1. **Can every device be assumed to have a gyroscope?** No. Query for the sensor and provide a fallback.
2. **When should a screen listener usually be registered?** When the relevant screen is active, then unregistered when it pauses or stops needing data.
3. **Why not always request the fastest sampling rate?** It can consume power and processing time without improving the feature.
4. **Why use event timestamps?** Sensor callbacks may not arrive at uniform intervals.
5. **What does a low-pass filter trade off?** It reduces rapid noise but can make the response slower.

## Solved exercises

1. **An app registers a sensor listener on screen entry but never unregisters it.** Unregister when the screen pauses or the feature ends, and ensure cleanup also occurs when the Activity is destroyed.
2. **A step visualization updates too slowly after aggressive smoothing.** Reduce the filter strength or use a more appropriate sensor and measure the behavior.
3. **A feature assumes the accelerometer's X axis always points right.** Account for device rotation or use coordinate transforms so the interpretation matches the current display orientation.
4. **An app stores raw motion data indefinitely for a simple tilt control.** Process samples in memory and retain only the minimum information required by the feature.

## Solved coding challenge: smooth one measurement

Create a basic exponential smoothing function. The `alpha` value should be between 0 and 1. A higher value follows new measurements more quickly.

```kotlin
fun smooth(previous: Float?, current: Float, alpha: Float): Float {
    require(alpha in 0f..1f)
    return previous?.let { alpha * current + (1f - alpha) * it } ?: current
}
```

For `previous = 10`, `current = 14`, and `alpha = 0.25`, the result is 11. A null previous value initializes the filter using the current sample.

## Chapter recap

Sensors provide changing measurements whose availability, timing, and noise vary by device. Check capabilities, collect only while needed, use suitable rates and filters, account for coordinates and timestamps, and treat sensor data as private.

## Further reading

- [Official documentation](https://developer.android.com/develop) - consult the primary documentation for this chapter topic and current details.
