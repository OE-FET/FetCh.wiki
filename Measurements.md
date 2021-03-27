# Measurement Classes

Measurement routines in FetCh are defined by `FMeasurement` (i.e. "FetCh
Measurement") classes. These follow a specific format that allows FetCh to
interface with them - automatically generating the necessary graphical user
interfaces (i.e. text boxes, buttons etc) needed to facilitate their use by the
user.

This means that the measurements themselves are completely decoupled from the
user interface code so that you don't need to know a thing about how the GUI in
FetCh works to introduce a new measurement type.

In total, we need to do five things:

1. Give the measurement a name and unique identifier
2. Define what parameters we need to ask the user for before running
3. Define what instruments need selection and configuration by the user before running
4. Write the code for what we want the measurement to do when run
5. Define how data from these measurements should be processed and plotted

## 1. Giving it a name

The first thing to do is to define your class. Create a new Kotlin class and make it extends `FMeasurement` like so:

```kotlin
class MyMeasurement : FMeasurement(name, fileName, tag) {

}
```

If you are unfamiliar with Kotlin's syntax, this essentially means: *define a new
class called "MyMeasurement" that extends from the FMeasurement class*. As we
can see `FMeasurement` needs to be provided with three parameters: `name`,
`fileName` and `tag`. Quite simply, `name` is just what you want the
human-readable name of the measurement type to be - this is the text that FetCh
will use when referring to this type of measurement to the user. The second
parameter, `fileName`, is what you want it to use as the default file name to
use when saving results from this type of measurement. Finally, `tag`, should be
a unique label that will be written to files produced by this measurement so
that FetCh can later recognise them as such when loading them back in later.

For instance, if we wanted to write a two-wire conductivity measurement:

```kotlin
class TWConductivity : FMeasurement("Two-Wire Conductivity Measurement", "TWConductivity", "TWC") {

}
```

Therefore, when a measurement of this type is run, it will show-up in any
graphical user interface elements as a "Two-Wire Conductivity Measurement", will
create files called "TWConductivity" (unless the user overrides that) and each
of those files will have a label of "TWC" embedded in them to indentify them as
two-wire conductivity result files to FetCh.

We have now defined a new measurement, by essentially giving it a name. However,
we still need to:

1. Define what parmeters the user needs to give the measurement
2. Define what instruments/channels the user needs to supply for the measurement
3. Define what the measurement is going to do

## 2. Defining required user-input parameters

Now that we have our class, we can start adding things to it. The first thing to
think about and add is what parameters we want it to tell FetCh to ask the user
for. For instance, if we continue with our two-wire conductivity example, we
would want FetCh to ask the user for what values of current to sweep over.

The first thing to do is define class variables to hold the values of these
parameters. Then you need to register them as being measurement parameters by
use of the `addParameter(...)` method in the `init` block of your class. This
requires you to specify the section title you want the parameter to be displayed
under, the name of the parameter itself, the default value of the parameter and
what to do with the value when it has been confirmed by the user by using a
lambda like so:

```kotlin
addParameter("Section", "Name", variable) { variable = it }
```

For our example, let's say we want:

- Delay time between setting current and measuring voltage
- A text field to enter any notes about the measurement
- Number of repeat measurements to take
- Checkbox to enable/disable averaging
- Range input for source-drain current values to source

We would therefore write:

```kotlin
class TWConductivity : FMeasurement("Two-Wire Conductivity Measurement", "TWConductivity", "TWC") {
    
    var delay   = 500
    var notes   = ""
    var repeats = 10
    var useAvg  = true
    var range   = Range.linear(-10e-6, +10e-6, 5)

    init {

        addParameter("Basic", "Delay Time [s]", delay/1000.0) { delay   = (it * 1000).toInt() }
        addParameter("Basic", "Notes", notes)                 { notes   = it }
        addParameter("Averaging", "Repeat Count", repeats)    { repeats = it }
        addParameter("Averaging", "Use Averaging", useAvg)    { useAvg  = it }
        addParameter("Source-Drain", "Current [A]", range)    { range   = it }

    }

}
```

If we were to define our parameters as we have done above then when trying to
add a measurement of this type to the measurement queue Fetch will present the
user will the following window:

<p align="center"><img src="https://i.imgur.com/DtyHLxl.png"/></p>

Note that a parameter called "Name" is always automatically added to the "Basic"
section with its default value being what we defined as the `fileName` when
defining the class. This is what's used by FetCh to determine the file name of
the outputted CSV data from this measurement.

## 3. Defining required instruments

Similar to how FetCh asks the user to input required parameters for the
measurement, it can also ask the user to select which instruments/channels they
would like to be used for specific purposes - allowing for said instruments to
be configured in the process. This is defined similarly by using the
`addInstrument(...)` method.

Much like with parameters, you need to first define a variable to hold onto the
instrument once it's configured followed by you registering it in the `init`
block. However, depending on whether the instrument is required for the measured
or is optional, you will need to do this slightly differently.

For required instruments you will need to declare your variable with the
`lateinit` keyword and declare the type. For optional instruments you do not use
the `lateinit` keyword and declare the type with a `?` to indicate that it's
"nullable" and assign it `null`.

```kotlin
// Required instrument
lateinit var required: Type

// Optional instrument
var optional: Type? = null
```

For the instrument type you will want to specify the relevant JISA instrument
interface for the type of instrument you need. These are:

- `VMeter` - Voltmeter
- `IMeter` - Ammeter
- `VSource` - Voltage Source
- `ISource` - Current Source
- `IVMeter` - Multimeter
- `IVSource` - Voltage and Current Source
- `SMU` - Source-Measure Unit
- `TMeter` - Thermometer
- `TC` - Temperature Controller
- `LockIn` - Lock-in amplifier
- `DPLockIn` - Dual-Phase Lock-in amplifier

```kotlin
class TWConductivity : FMeasurement("Two-Wire Conductivity Measurement", "TWConductivity", "TWC") {
    
    var delay   = 500
    var notes   = ""
    var repeats = 10
    var useAvg  = true
    var range   = Range.linear(-10e-6, +10e-6, 5)

    lateinit var currentSource: ISource
    lateinit var voltMeter: VMeter

    var thermometer: TMeter? = null


    init {

        addParameter("Basic", "Delay Time [s]", delay/1000.0) { delay   = (it * 1000).toInt() }
        addParameter("Basic", "Notes", notes)                 { notes   = it }
        addParameter("Averaging", "Repeat Count", repeats)    { repeats = it }
        addParameter("Averaging", "Use Averaging", useAvg)    { useAvg  = it }
        addParameter("Source-Drain", "Current [A]", range)    { range   = it }

        addRequiredInstrument("Current Source", ISource::class) { currentSource = it }
        addRequiredInstrument("Voltmeter", VMeter::class)       { voltMeter     = it }
        addOptionalInstrument("Thermometer", TMeter::class)     { thermometer   = it +}

    }

}
```

## 4. Writing the measurement code

## 5. Defining what to do with the data

## FMeasurement Structure



## The `checkForErrors()` Method

This method for making sure that everything is in-order before the measurement
is started. Generally speaking, this is where you will make sure that every
instrument that your measurement will require has been configured by the user

## User-Configurable Parameters

If you want your measurement to have parameters that the user can define themselves when adding an instance of your measurement to the measurement queue, you can do so by creating `Parameter` objects. Quite simply, you just need to define them in your measurement class and assign them to a class variable.

There are different types of `Parameter` object depending on what data-type the user is required to input. For instance, you may want a number or you may want a checkbox. The different types are listed below:

```kotlin
// For general numbers
DoubleParameter("Section", "Name", "Unit", defaultValue)

// For integer numbers
IntegerParameter("Section", "Name", "Unit", defaultValue)

// For check-boxes
BooleanParameter("Section", "Name", "Unit", defaultValue)

// For numerical ranges (useful for sweeps)
RangeParameter("Section", "Name", "Unit", defaultMin, defaultMax, defaultStepCount)

// For text
StringParameter("Section", "Name", "Unit", "Default Value")
```

The first argument, `"Section"`, defines which section of the configuration window this parameter will be shown in when presented to the user. The second argument, `"Name"`, defines the text that will display next to the input field. The `defaultValue` argument is whatever the default value of the field should be if there's no previous value to load-up. If the field doesn't have any units then just supply it with `null` for the unit argument.

For instance, if we wanted the user to specify a range of voltages to sweep over, and how many times they wanted to perform this sweep we could write:

```kotlin
class MyMeasurement : FMeasurement("Measurement Name", "File", "Tag") {

    val voltageRangeParam = RangeParameter("Sweep", "Voltage", "V", 0.0, 60.0, 61)
    val sweepCountParam   = IntegerParameter("Sweep", "No. Sweeps", null, 5)

    ...

}
```

The result is that now when the user adds the measurement FetCh will automatically generate the following graphical interface for the user to specify what they want for these parameters like so:

<p align="center"><img src="https://i.imgur.com/vjtPHlh.png"/></p>

> Note that the Name field is automatically supplied by FetCh with the default value being the file name defined when defining the `FMeasurement` class. This is used to determine the file name to use for outputting the results of the measurement.

You can access the values that the user has input by calling `.value` on the object in the `run()` method.
```kotlin
class MyMeasurement : FMeasurement("Measurement Name", "File", "Tag") {

    val voltageRangeParam = RangeParameter("Sweep", "Voltage", "V", 0.0, 60.0, 61)
    val sweepCountParam   = IntegerParameter("Sweep", "No. Sweeps", null, 5)

    ...

    override fun run(results: ResultTable) {

        val voltages = voltageRangeParam.value
        val count    = sweepCountParam.value

        for (i in 0 until count) {

            for (voltage in voltages) {

                // Measurement code here

            }

        }

    }

}
```

## User-Configurable Instruments

If you want the user to be able to specify which instruments to use for what purposes as well as set their parameters with instrument configuration panels, then you can do that too. To do this, you need to do two things: you need to add the instrument configuration to the measurement and you need to create a variable that FetCh can then assign the configured instrument to when the measurement runs.

For instance, let's say we wanted our measurement to require two SMU channels: one for the source-drain channel but also one to measure a four-point-probe voltage:

```kotlin
class MyMeasurement : FMeasurement("Measurement Name", "File", "Tag") {

    // First we define variables that will hold the instruments when run
    var sourceDrain: SMU? = null
    var fourProbe:   SMU? = null

    // Now we define the configurations. The bit in the {...} tells it where to assign
    // the configured instrument object once its configured and ready for use. For instance
    // { sourceDrain = it } should read as: "assign it to sourceDrain".
    val sdConfig = addInstrument("Source-Drain Channel", SMU::class) { sourceDrain = it }
    val fpConfig = addInstrument("Four-Point Probe Channel", SMU::class) { fourProbe = it }

}
```

The reason why the variables are defined as being type `SMU?` instead of just `SMU` is that the configuration panels could return `null` if the user chooses not to configure the instrument/channel. In some cases this may be desired - where certain channels are optional for instance. The `?` indicates that the variable can either hold an `SMU` object or `null` (i.e. it is "nullable").

Now, when configuring the measurement the user will see the following on the "Instruments" tab of the configuration window:

<p align="center"><img src="https://i.imgur.com/OxuhEpQ.png"/></p>

By the time `checkForErrors()` and `run()` are called, the objects representing the configured instruments/channels from these panels will have been assigned to the `sourceDrain` and `fourProbe` variables respectively, thus allowing easy access.

```kotlin
class MyMeasurement : FMeasurement("Measurement Name", "File", "Tag") {

    var sourceDrain: SMU? = null
    var fourProbe:   SMU? = null

    val sdConfig = addInstrument("Source-Drain Channel", SMU::class) { sourceDrain = it }
    val fpConfig = addInstrument("Four-Point Probe Channel", SMU::class) { fourProbe = it }

    override fun checkForErrors(): List<String> {

        val errors = ArrayList<String>()

        /* Only the source-drain channel is required for the measurement
           The four-probe channel is optional */
        if (sourceDrain == null) {
            errors += "Source-Drain Channel is not configured"
        }

        return errors

    }

    override fun run(results: ResultTable) {

        /* We know sourceDrain is not null, so we can tell Kotlin this
           by using the !! assertion like so: */
        val sourceDrain = sourceDrain!!

        sourceDrain.turnOn()

        /* Because fourProbe is optional, it may be null.
           By putting a "?" before the dot we are telling
           kotlin to only do this if fourProbe is not null */
        fourProbe?.turnOn()

        /* If a method call is supposed to return a value,
           then in the event of fourProbe being null, the "?"
           will instead cause it to return null. We can use the "?:"
           operator to specify what value we'd like instead
           of null. In this case we've chosen NaN (not a number) */
        val voltage = fourProbe?.voltage ?: Double.NaN

    }

}
```

## Example: Two Wire Conductivity

Let's return to our example of `TWConductivity`, using everything we've covered to write a full `FMeasurement` class:

```kotlin
class TWConductivity : FMeasurement("Two Wire Conductivity", "TWCond", "TWC") {

    var ground:      SMU?    = null
    var sourceDrain: SMU?    = null
    var sourceGate:  SMU?    = null
    var thermometer: TMeter? = null

    val groundConfig      = addInstrument("Ground Channel (for SPAs)", SMU::class)       { ground      = it }
    val sourceDrainConfig = addInstrument("Source-Drain Channel (required)", SMU::class) { sourceDrain = it }
    val sourceGateConfig  = addInstrument("Source-Gate Channel (optional)", SMU::class)  { sourceGate  = it }
    val thermometerConfig = addInstrument("Thermometer (optional)", TMeter::class)       { thermometer = it }

    val delayTime           = IntegerParameter("Basic", "Delay Time", "ms", 500)
    val repeatCount         = IntegerParameter("Basic", "Repeat Count", null, 10)
    val repeatDelay         = IntegerParameter("Basic", "Repeat Delay", "ms", 0)
    val sourceDrainVoltages = RangeParameter("Source-Drain", "Voltage", "V", 0.0, 60.0, 61)
    val sourceGateVoltage   = DoubleParameter("Source-Gate", "Voltage", "V", 0.0)
    val useSourceGate       = BooleanParameter("Source-Gate", "Use Gate?", null, false)

    override fun checkForErrors(): List<String> {

        val errors = ArrayList<String>()

        // Source-Drain is always required
        if (sourceDrain == null) {
            errors += "Source-Drain Channel is not configured"
        }

        // Source-Gate is only required if we're using a gate voltage
        if (useSourceGate.value && sourceGate == null) {
            errors += "Source-Gate Channel is not configured"
        }

        return errors

    }

    override fun getColumns(): Array<Col> {

        return arrayOf(
            Col("SD Voltage", "V"),
            Col("SD Current", "A"),
            Col("SD Current Error", "A"),
            Col("SG Voltage", "V"),
            Col("SG Current", "A"),
            Col("Temperature", "K")
        )

    }

    override fun run(results: ResultTable) {

        // Get user-configured parameter values
        val sdVoltages = sourceDrainVoltages.value
        val sgVoltage  = sourceGateVoltage.value
        val useGate    = useSourceGate.value
        val delay      = delayTime.value
        val repeat     = repeatCount.value
        val repDelay   = repeatDelay.value

        // Source-Drain cannot be null
        val sourceDrain = sourceDrain!!

        // If we're not using gate, then just make it null
        val sourceGate  = if (useGate) sourceGate else null

        // Turn everything off while we set them up - just in case
        sourceDrain.turnOff()
        ground?.turnOff()
        sourceGate?.turnOff()

        // Apply optional voltages if configured
        ground?.voltage     = 0.0
        sourceGate?.voltage = sgVoltage

        // Set up first voltage value
        sourceDrain.voltage = sdVoltages.first()

        // Turn everything back on
        ground?.turnOn()
        sourceGate?.turnOn()
        sourceDrain.turnOn()

        for (voltage in sdVoltages) {

            sourceDrain.voltage = voltage
            sleep(delay)

            // Take repeat measurements of current, with given delay in-between repeats
            val current = Repeat.run(repeat, repDelay) { sourceDrain.current }

            results.addData(
                voltage,                               // Source-Drain Voltage
                current.mean,                          // Mean of repeat current measurements
                current.standardDeviation,             // Estimate error from std deviation
                sourceGate?.voltage ?: Double.NaN,     // SG Voltage, NaN if no gate
                sourceGate?.current ?: Double.NaN,     // SG Current, NaN if no gate
                thermometer?.temperature ?: Double.NaN // Temperature, NaN if no thermometer
            )

        }

    }

    override fun onInterrupt() {
        // Nothing to do here
    }

    override fun onError() {
        // Nothing to do here
    }

    override fun onFinish() {

        // runRegardless will run the code it's given and ignore any exceptions it might throw
        // this is important here, as we don't want one of these failing to stop it from
        // trying to run the rest of them
        runRegardless { sourceDrain?.turnOff() }
        runRegardless { ground?.turnOff() }
        runRegardless { sourceGate?.turnOff() }

    }

}
```

## Registering Measurement Class with FetCh

To tell FetCh about your measurement class, so that it gets added to the relevant menus etc, you will need to edit the `Measurements` class. Specifically, you will need to add an entry to `types` list:

```kotlin
    val types = listOf(
        Config(::Output,        ::OutputResult,   ::OutputPlot),
        Config(::Transfer,      ::TransferResult, ::TransferPlot),
        Config(::VSync,         ::TransferResult, ::SyncPlot),
        Config(::Conductivity,  ::CondResult,     ::FPPPlot),
        Config(::ACHall,        ::ACHallResult,   ::ACHallPlot),
        Config(::DCHall,        ::DCHallResult,   ::DCHallPlot),
        Config(::TVMeasurement, ::TVResult,       ::TVPlot),
        Config(::TVCalibration, ::TVCResult,      ::TVCPlot)
    )
```
You will need to add it in this format:

```kotlin
Config(::MyMeasurement, ::MyResult, ::MyPlot)
```

where `MyMeasurement` is the name of your new measurement class, `MyResult` is the name of the class that will deal with and process the raw data from measurements of this type and `MyPlot` is the `Plot` class that should be used to graphically display measurements of this type.