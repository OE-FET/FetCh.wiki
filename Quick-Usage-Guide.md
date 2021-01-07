<p align="center"><img src="https://i.imgur.com/3yG9Lyt.png"/></p>

# Quick Usage Guide

This guide is intended to be a brief set of instructions on how to use a copy of FetCh that has already been set-up.

### Contents

1. Start-Up
2. Setting-Up Measurements
3. Running Measurements
4. Viewing Results
5. Analysing Results

## Start-Up

When you start-up FetCh, it will attempt to connect to all the instruments it is configured to use. If there are no instruments configured, you will see this warning:

<p align="center"><img src="https://i.imgur.com/K2m9d4P.png"/></p>

If you see this, then it means FetCh has not yet been set-up on your system, and you should probably go and follow the "Quick Set-Up Guide" before attempting this one.

Normally, however, you will see a window like the following:

<p align="center"><img src="https://i.imgur.com/T0kVcl8.gif"/></p>

This lists all the instruments that have been configured and will go through each of them one-by-one attempting to establish a connection to them. Upon a connection being successfully established, the icon next to the instrument will become a green tick/check-mark. Upon failure, it will become a red exclamation mark (!).

If one or more connections fail, you will see an error message telling you so. You will then be taken to the "Connections" page where the error(s) can be seen.

<p align="center">
<table>
<tr><th>All Connections Succeeded</th><th>One Connection Failed</th></tr>
<tr><td><img src="https://i.imgur.com/Ua1aFxV.png"/></td><td><img src="https://i.imgur.com/v8fJu0B.png"/></td></tr>
</table>
</p>

In this case, our connection to a Stanford Research Systems SR830 lock-in amplifier failed because it was configured to connect to the wrong GPIB address.

<p align="center"><img src="https://i.imgur.com/UYgusLC.png"/></p>

The most common reasons for connections failing are:

- Instrument in use - fixed by closing any other software that might be trying to use the instrument
- Incorrect address - fixed by correcting the address
- Dangling connections - fixed by restarting the instrument
- Loose connections - fixed by making sure any connecting wires are secured
- Instrument off - fixed by turning the instrument on

## Setting-Up Measurements

After starting-up successfully, you will be presented with the "Measurement" page.

<p align="center"><img src="https://i.imgur.com/hsQ5ShD.png"/></p>

On the left you will see the "Measurement Parameters" panel. Here you can tell FetCh:

* The name of your device/set of measurement
* Where to output measurements result to
* The dimensions and dielectric details of your device

In our example we have told FetCh:

* These measurements should be called "DeviceName"
* These measurements should output to "/home/william/Desktop" (i.e. the Desktop folder)
* Our device is 420um x 105um x 40nm in size with a four-point probe separation of 140um
* The dielectric layer on our device is CYTOP and is 400nm thick

<p align="center"><img src="https://i.imgur.com/Zc3DyyY.png"/></p>

On the right is the Measurement Queue. This where you can queue-up measurements to run sequentially, allowing you to design your own measurement sequences. Currently, there are no measurements queued, hence the list is empty:

<p align="center"><img src="https://i.imgur.com/vs6fOb8.png"/></p>

By clicking the "Add" button, we will get a drop-down menu of possible measurements, actions and sweeps to add to the queue, like so:

<p align="center"><img src="https://i.imgur.com/lVG8fuV.png"/></p>

Options under "Measurements" are each a single measurement (i.e. an action that produces data), like Conductivity measurements, Output Curves etc. Those under "Actions" are are actions that produce no data, for instance changing temperature or waiting for a specified amount of time. The options under "Sweeps" are special kinds of loops that will repeat whichever measurements/actions you want for different values of something. For instance, "Temperature Sweep" will allow you to repeat a set of measurements/actions at multiple different temperatures.

For our example, let's say we want to measure the conductivity of our device. To do this, we should add a "Conductivity" measurement to the queue:

<p align="center"><img src="https://i.imgur.com/JGj7ObO.gif"/></p>

Doing so will open a window that lets us configure the conductivity measurement. Notice that this window has two tabs: "Parameters" and "Instruments":

### Parameters

<p align="center"><img src="https://i.imgur.com/KRMMMkh.png"/></p>

<p>Here you set the measurement parameters. These normally consist of things like integration and delay times as well as current/voltage values to use in the measurement.</p>
<p>For our example of Conductivity, these are:</p>
<ul>
<li>Integration time</li>
<li>Delay time</li>
<li>First value in current sweep</li>
<li>Last value in current sweep</li>
<li>Number of steps in current sweep</li>
<li>Whether the sweep should go both ways</li>
<li>Whether a gate voltage should be applied during the measurement</li>
</ul>

Let's say we want to sweep from -50uA to +50uA in 25 steps, waiting 500ms after setting each current value before measuring (ie a 500ms delay time). Therefore, we enter `-50x10^-6` and `+50x10-6` in the "Start [A]" and "Stop [A]" fields respectively, `25` in the "No. Steps" field and `500x10^-3` into the "Delay Time [s]" field like so:

<p align="center"><img src="https://i.imgur.com/IzXxxPJ.gif"/></p>

### Instruments

<p align="center"><img src="https://i.imgur.com/K075Vsp.png"/></p>

<p>Here you choose which instruments and channels on those instruments to use for specific purposes in the measurement. For instance, you will often need to select which SMU channel to use as the Source-Drain channel or, if you're using an SPA, which channel is Ground/Source and which channel is Drain.</p>
<p>In our example of conductivity, we can choose instruments to be:</p>
<ul>
<li>Ground (for SPAs, otherwise optional)</li>
<li>Source-Drain Channel (required)</li>
<li>Source-Gate Channel (only required if applying a gate voltage)</li>
<li>Four-Point Probe Channel 1 (optional)</li>
<li>Four-Point Probe Channel 2 (optional)</li>
</ul>

For our example, we want to perform a four-point probe conductivity measurement using the four-point measurement functionality of our connected SMU named "SMU 1". Our SMU also has multiple channels, and our set-up is connected such that "Channel 2" is the one being used. Therefore, we select "SMU 1" in the "Source-Drain Channel" panel then select "Channel 2" in the channel selection and then tick the "Four Point Probe" option like so:

<p align="center"><img src="https://i.imgur.com/mkqq5OH.gif"/></p>


FetCh will figure out how best to perform the measurement with the instruments you configure. So in our case, it will perform a four-point probe conductivity measurement using the four-point probe functionality of the SMU we've configured to be used as the Source-Drain channel. If we had, for instance, configured a separate SMU channel or other voltmeter to be one of the "Four-Point Probe" channels, then it would perform a four-point probe conductivity measurement using the current set by the Source-Drain SMU and the voltage measured by the Four-Point Probe SMU/Voltmeter.

### Adding to Queue

<p align="center"><img src="https://i.imgur.com/OGAb6is.gif"/></p>

When you press "OK" the measurement will be added to the queue. You can edit any of the parameters after adding it to the queue by double-clicking on it in the queue which will re-open the configuration window. Repeat this process to add all the measurements you want to perform to the queue:

<p align="center"><img src="https://i.imgur.com/2qNtio2.png"/></p>

## Measurement Sweeps

You can run measurements over a sweep of values by using one of the "Sweep" options in the "Add..." menu. For instance, if you want to run a set of measurements over a sweep of temperature, you can add a "Temperature Sweep" item. Doing so will present you with a window like so:

<p align="center"><img src="https://i.imgur.com/Nqjm8Pz.png"/></p>

The left-hand-side panel is where you can configure the sweep values and the right-hand-side panel is where you can add the measurements/actions to be run at each value of temperature. In this case (i.e. a temperature sweep), we can set where the sweep should begin, where it should end, how many temperature set-points there should be and the criteria FetCh should use to determine when the temperature reported by the temperature controller is stable. In the case of the screenshot above, it will:

- Start at 300 K and go down to 100 K in a total of 3 steps (i.e. 300 K, 200 K and 100 K)
- Wait until the temperature remains within 1% of the set-point before considering it "stable" and starting measurements
- At each temperature value, after stabilising, run a transfer measurement followed by an output measurement

As with individual measurements, there is an "Instruments" tab where you can configure which temperature controller, PID Loop, sensor and PID values to use:

<p align="center"><img src="https://i.imgur.com/VbLi2z1.png"/></p>

When pressing "OK", the sweep will be automatically generated and added to the measurement queue like so:

<p align="center"><img src="https://i.imgur.com/Eagrp2f.png"/></p>

## Running Measurements

With all the measurements you want to run added to the queue, and all the device parameters correctly entered in the panel on the left, simply press "Start" to cause FetCh to run through each measurement in the queue sequentially.

<p align="center"><img src="https://i.imgur.com/JiVvh3A.png"/></p>

Measurements/actions that complete successfully will have a green tick next to them. Those that encounter an error will have a red exclamation mark next to them. The currently running measurement/action will have a yellow hourglass next to it. Any measurement yet to run will have three grey dots next to it.

If the currently running action has data to show, it will be plotted live on the right-hand side. For example, during our conductivity measurement:

<p align="center"><img src="https://i.imgur.com/g01N39t.gif"/></p>

## Viewing Results

The results of completed measurements are shown on the "Results" page. You can access this by selecting "Results" on the left-hand side-bar.

<p align="center"><img src="https://i.imgur.com/fEmmFQt.png"/></p>

This will open the "Results" page where the results of all completed measurements can be found. Each loaded measurement result will be listed on the left-hand side. Clicking on one of these will cause the results to display on the right-hand side.

<p align="center"><img src="https://i.imgur.com/orxx9Ab.png"/></p>

You can load in results from previously run measurements, either file-by-file or by entire directories at a time by using the "Add..." menu button:

<p align="center"><img src="https://i.imgur.com/4UAwosm.gif"/></p>