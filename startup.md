# Quick Usage Guide

### Contents

1. [Introduction](./introduction)
2. **Start-Up**
3. [Setting-Up Measurements](./setup)
4. [Measurement Sweeps](./sweeps)
5. [Running Measurements](./running)
6. [Viewing Results](./results)
7. [Analysing Results](./analysis)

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
- Instrument made by Oxford Instruments - no known fix

<hr/>
<table align="center">
<tr>
<td align="left"><a href="./introduction">&lt; Previous Page: Introduction</a></td>
<td width="500"></td>
<td align="right"><a href="./setup">Next Page: Setting-Up Measurements &gt;</a></td>
</tr>
</table>