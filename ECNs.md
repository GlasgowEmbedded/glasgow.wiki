# Changes between revisions

Items that impact functionality and should be retrofit to existing units are marked with ❗ (see the linked fix).

## revC1

* Added FB1 ferrite bead to VBUS
* ❗[<sup>1</sup>](#revc0-fix-1) Added R41 and R42 1kΩ discharge resistors for VIO buses.
* ❗[<sup>2</sup>](#revc0-fix-2) Replaced TCA9534 with PCA6408 (U5, U19) and removed level shifters (U32, U33, R36-R39)

# Required fixes for existing units

## revC0 Fix 1
* Add 1kΩ discharge resistors between pins 2 and 4 of J2 and J3 (the A/B port connectors).

[<img src="https://user-images.githubusercontent.com/98387/53827582-d0260700-3fbe-11e9-8595-98d5db4fe017.jpg" width=300>](https://user-images.githubusercontent.com/98387/53827582-d0260700-3fbe-11e9-8595-98d5db4fe017.jpg)
[<img src="https://user-images.githubusercontent.com/98387/53827591-d3b98e00-3fbe-11e9-9744-42ec2d0abc1f.jpg" width=300>](https://user-images.githubusercontent.com/98387/53827591-d3b98e00-3fbe-11e9-9744-42ec2d0abc1f.jpg)

## revC0 Fix 2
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

