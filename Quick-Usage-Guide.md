# Quick Usage Guide

This guide is intended to be a brief set of instructions on how to use a copy of FetCh that has already been set-up.

## Start-Up

When you start-up FetCh, it will attempt to connect to all the instruments it is configured to use. If there are no instruments configured, you will see this warning:

<p align="center"><img src="https://i.imgur.com/K2m9d4P.png"/></p>

If you see this, then it means FetCh has not yet been set-up on your system, and you should probably go and follow the "Quick Set-Up Guide" before attempting this one.

Normally, however, you will see a window like the following:

<p align="center"><img src="https://i.imgur.com/ZsiScLM.png"/></p>

This lists all the instruments that have been configured and will go through each of them one-by-one attempting to establish a connection to them. Upon a connection being successfully established, the icon next to the instrument will become a green tick/check-mark. Upon failure, it will become a red exclamation mark (!).

If one or more connections fail, you will see an error message telling you so. You will then be taken to the "Connections" page where the error(s) can be seen.

<p align="center">
<table>
<tr><th>All Connections Succeeded</th><th>One Connection Failed</th></tr>
<tr><td><img src="https://i.imgur.com/Ua1aFxV.png"/></td><td><img src="https://i.imgur.com/v8fJu0B.png"/></td></tr>
</table>
</p>

In this case, our connection to a Stanford Research Systems SR830 lock-in amplifier failed because it was configured to connect to the wrong GPIB address.

<p align="center"><img src="https://i.imgur.com/P8Rx7xS.png"/></p>

The most common reasons for connections failing are:

- Instrument in use - fixed by closing any other software that might be trying to use the instrument
- Incorrect address - fixed by correcting the address
- Dangling connections - fixed by restarting the instrument
- Loose connections - fixed by making sure any connecting wires are secured
- Instrument off - fixed by turning the instrument on

## Measurements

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