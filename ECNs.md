# Changes between revisions

Items that impact functionality and for which a retrofit is required for existing units are marked with ❗ (see the linked fix). Items that impact functionality and cannot be retrofitted to existing units are marked with ⚠ (see the linked note). Items marked 🛈 impact functionality but are optional to implement for existing units, depending on user requirements.

## revC1

* Added FB1 ferrite bead to VBUS
* ❗[<sup>1</sup>](#revc0-fix-1) Added R41 and R42 1kΩ discharge resistors for VIO buses.
* ❗[<sup>2</sup>](#revc0-fix-2) Replaced TCA9534 with PCA6408 (U5, U19) and removed level shifters (U32, U33, R36-R39)
* ❗[<sup>3</sup>](#revc0-fix-3) Added level shifter to SYNC pin
* ⚠[<sup>1</sup>](#revc0-note-1) Connected spare FPGA pin to CLKREF
* 🛈[<sup>1</sup>](#revc0-info-1) Added ESD protection
* Changed AUX connector from 1.27mm pitch to 2.54mm pitch
* Updated LED resistor values to match brightness
* Added additional testpoints to the rear
* Replaced MIC5355-S4YMME with TLV73312PQDRVRQ1 & TLV75533PDRVR
* Added LEDs to indicate Vio power state
* Increased mounting hole size from 3.2mm to 3.5mm

# Required fixes for existing units

## revC0 Fix 1
### Problem
We have no explicit way to drain charge on decoupling on Vio, and the load intrinsic to Glasgow itself would require up to one second of discharge time. We need to drain Vio before configuring the FPGA, as otherwise the FPGA unconfigured state would cause all I/O pins to drive high.

### Fix

* Add 1kΩ discharge resistors between pins 2 and 4 of J2 and J3 (the A/B port connectors).

[<img src="https://user-images.githubusercontent.com/98387/53827582-d0260700-3fbe-11e9-8595-98d5db4fe017.jpg" width=300>](https://user-images.githubusercontent.com/98387/53827582-d0260700-3fbe-11e9-8595-98d5db4fe017.jpg)
[<img src="https://user-images.githubusercontent.com/98387/53827591-d3b98e00-3fbe-11e9-9744-42ec2d0abc1f.jpg" width=300>](https://user-images.githubusercontent.com/98387/53827591-d3b98e00-3fbe-11e9-9744-42ec2d0abc1f.jpg)

## revC0 Fix 2
### Problem
The TCA9517 level shifters cannot be connected B-side to B-side, or else they go into oscillation. The datasheet warns that this is not a supported configuration, but does not explain the oscillation behavior. A misunderstanding of how the shifters operate internally led us to conclude that B-side to B-side would be acceptable for our application anyway. This causes the I²C bus to lock up when both Vio sides are powered and either TCA9534 is addressed, requiring a manual power cycle. It turns out the TCA9534s can operate with the I²C bus at a different voltage with minimal leakage backwards into Vio, so removing one level shifter is the simplest fix. PCA6408 is an alternate software-compatible part that features built-in I²C level shifting.

### Fix

*At least one* of the following modifications must be performed:

B side:

* Remove U32, R36, R37
* Add a jumper between pins 2 and 7 of U32
* Add a jumper between pins 3 and 6 of U32

AND/OR A side:

* Remove U33, R38, R39
* Add a jumper between pins 2 and 7 of U33
* Add a jumper between pins 3 and 6 of U33

Note: this will introduce about 50mV / 50µA of leakage into Vio on whichever side(s) the modification is performed on, when Vio is off. This could be resolved by replacing the TCA9534 with a PCA6408, but the pinout has some slight differences that would require additional rework.

[<img src="https://user-images.githubusercontent.com/98387/53827598-d61be800-3fbe-11e9-9837-81efc3867e47.jpg" width=300>](https://user-images.githubusercontent.com/98387/53827598-d61be800-3fbe-11e9-9837-81efc3867e47.jpg)

## revC0 Fix 3
### Problem
R10 is too low; revB used a LED driver pin on the iCE40 to drive SYNC, but revC doesn't have those any more. This only matters if you plan to use the SYNC functionality. revC1 has a level shifter instead.

### Fix
Replace R10 (to the right of the iCE40) with a 1k resistor. This is not fully equivalent to the revC1 shifter implementation, but allows basic SYNC functionality and should work with revC1 bitstreams.

# Non-actionable changes
## revC0 Note 1
On revC0, the PLL attached to the FX2 I/O bank can only be used with CLKREF as an input, because it takes over that I/O cell and the only way to keep CLKREF accessible is routing it through the PLL's bypass output. RevC1 routes CLKREF to an additional spare FPGA pin, so that the PLL may be used with any input by applets.

# Optional / informational changes
## revC0 Info 1
RevC0 had no ESD protection on external connectors.

Retrofitting the same protection IC is not viable as it is a tiny package, but revC0 users concerned about ESD may instead opt to add equivalent protection on their own. Since all 8 I/O pins on each connector have an adjacent GND pin on the other row, one option is to just solder a TVS diode across each pair (e.g. [ESD5Z5.0T1G](https://www.onsemi.com/pub/Collateral/ESD5Z2.5T1-D.PDF), which is used for SYNC and AUX on revC1), as well as across SYNC and (optionally) also from each AUX pin to GND.
