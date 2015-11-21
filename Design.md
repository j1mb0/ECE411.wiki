# Thermals
For a device like this one: http://www.diodes.com/_files/datasheets/DMN3024LSD.pdf it has a Thermal Resistance to Air (Rthja) of 100 C/W. So by the equation Tjunction = Tambient + (Power x Rthja) (Hall, Pg 503) we get a operating temperature of 95 Degrees, which is below the operational maximum but above what is recommended for commercial applications (0-70C).

The NTE403 has a Rthca of 20.3. The Dual N-Channel MOSFET package described above has a Thermal Resistance from junction to case (Rthjc) of... 40? That is at least what a couple of sources hinted at (seems a little high...). Maybe some thermal grease will lower that. Anyways, now Tjunction = Tambient + (Power x (Rthjc + Rthca). Tjunction = 67, just below the commercial range. Won't be perfect, but it will be fine. 

Can someone do this for the LEDs as well?

# Fanout
For our parallel circuits, is PWM from one output from the ATMEGA328 enough?

5 mA @ 4.9 V source current
Source: Figure 31-308. ATmega328: I/O Pin Output Voltage vs. Source Current (VCC = 5 V) from the atmega328 data sheet.

Igs leak current on the <a href="http://www.diodes.com/_files/datasheets/DMN3024LSD.pdf">Dual N-Channel MOSFET package </a> = .1 uA. We are all clear for fanout. If we put a 100k resistor on the output we get 5/100k = 50 uA. We could drive 500 of these chips. 



# Board Layout

First of all, let us choose PD2 (INT0) for ECHO on the SR04 and PD3 (TIMER2 OUT B) for TRIG on the SR04. This is so we can use a Timer to trigger the range finder as well as have the ultrasonic rangefinder trigger an input when it gets a distance. We will probably not use that functionality, but it may be useful. 

# LED Driver Design

Helpful Instructable: 
<a href="http://www.instructables.com/id/Circuits-for-using-High-Power-LED-s/step6/The-new-stuff-Constant-Current-Source-1/"> Circuits for Using High Power LEDs </a>

Just to save you time, we have two options for driving the LED:

1. Use a current limiting resistor. 

Pros: Cheap

Cons: For a 10 1W LED setup, we dissipate over 5 watts of power through the resistors. Maybe if we were selling a space heater / lamp solution, this would be perfect. I used this http://led.linear1.org/led.wiz for the calculation. 

2. Use a constant current source. 

Pros: High efficiency. 

Cons:
More difficult design. 
Best when input voltage is >= output voltage. (this is especially true for the <a href="http://www.ti.com/lit/ds/symlink/tps61161a.pdf"> LED Driver </a> that our current schematic uses)

Let me talk briefly about the TPS61161 LED Driver that we included in our design. I probably should not have pinned all my hopes on this device. 

This device follows the constant current output design, with some devilry involved so that it can 'remove' the Input Voltage >= Output Voltage requirement. That is why I chose this device. However, I refer to the device mechanics as devilry because it is for our purposes a lie. The output current, at an extremely abstract and optimistic view, is determined by:

Iout = (Vin * Ilim)/Vout

Where:

1. Iout = output current (desired 350 mA)
2. Vin  = Input Voltage  (desired 5 V)
3. Ilim = Output current limit (.7)
4. Vout = Output Voltage (basically 3.6 x number of LEDs in series)

As Vin increases, Iout increases. As Vout increases, Iout decreases. 

If I solve for Vout, I can find out how many LEDs I can drive in series. 

1. Vout = (Vin * Ilim)/Iout
2. Vout = (5 * .7)/.35
3. Vout = 10
4. Vout / 3.6 = 2.7 so 2 LEDs. 

To get our LED lamp at 800 Lumens, we will need 4 of these chips + their respective components. I have not priced this out yet, but I am getting the feeling it is getting expensive ($8 at a minimum)

Let me look at other options:  
1. Simply building the Constant Current source ourselves using resistors and mosfets. $1 per line. Need Vin > Vout for each line.   
2. <a href="http://www.luxdrive.com/content/4015-BoostPuck.pdf"> Buckpuck! </a> $$$ (~$21+) , needs digital pot to dim, and low efficiency at 5V.  

Okay, so Vin is a big deal. Here's research on this subject.

# Vin - Power Research:

First of all, our requirements quote battery usage. How does the design of our LED array effect the battery...

Let us assume we use a nice <a href="http://www.monoprice.com/Product?p_id=9752&gclid=CjwKEAiA3_axBRD5qKDc__XdqQ0SJAC6lecApnMrjYfJgsY17Ept5_Qg1Y32mPC3rvnCt4ct21slXxoC-Wfw_wcB">2600mAh usb rechargeable backup battery pack </a>. This is quite obviously the easiest and most likely path we will take.

Let us also assume we are using 1W LEDs that use 350 mAh and have a forward voltage drop of 3.6 V.

If we string the LEDs in series, the max current we will draw is 350 mAh. For a 2600 mAh battery, this will last 5.2 hours according to the <a href="http://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-battery-life"> Digikey Battery Life Calculator <a>. At 5V, we can only have 1 LED in series.

Now we if run the LEDs in parallel, the battery life is affected as such:

1. 2 x 350 = 700 mA: 2.6 Hours
2. 3 x 350 = 1050mA: 1.7 Hours
3. 4 x 350 = 1400mA: 1.3 Hours
4. ...
7. x 350 = 2800mA: .65 Hours

Example Setup:
If we want the lamp the run for 30 minutes on the battery charge and produce 800 Lumens, we can use 8 very simple PWM controlled constant current source driven LEDs in parallel off of the 5 V output from the battery. Because 5 V leaves 1.4 V leftover after the forward voltage drop, there will be a considerable drop in efficiency as this voltage gets dissipated across the MOSFET. There are ways to compensate for this.

Now, let us assume the same LEDs but we use 2 x 18650 3.7 V 2600mAh batteries in series. This results in 7.4 V 2600 mAh. The immediate benefit of this setup is that we gain the ability to have 2 LEDs in series. Thus our requirements of 800 lumens results in 4 LED lines at 350 mAh each, resulting in 1.3 hours of battery life. 

Extending this further, if we go for 4 18650 batteries, that is 4 LEDs per line. Then we only need two lines, and get a whopping 2.6 hours of battery life. 

The obvious downside of using the 18650 batteries is we need to use a charging circuit. 

Another downside is that these batteries are unregulated. That means you can overcharge and underdrain if you do not apply the correct logic. 

## Battery charging circuits

There are really cheap single cell chargers out there using the TP4056 chip. 
<a href="http://budgetlightforum.com/node/34765"> Here's a hack that makes a dual cell charger out of two of the chips </a>

Here is a less hacky way <a href="http://electronics.stackexchange.com/questions/105053/li-po-charging-circuit-question-switching-between-battery-and-power-supply"> using the MCP73833 for the battery charging chip. </a> Does this remind you guys at all of the Rocket team's battery charging circuit?

# Alternatives

Using a boost regulator to take the 5 V output of the usb battery backup to the voltage we want. $$$ or more complicated than a charging circuit. 

Eschew batteries altogether and get a nice <a href="http://www.amazon.com/Super-Power-Supply%C2%AE-Adapter-5-5x2-1mm/dp/B00DHP4WPO/ref=br_lf_m_nv2mfrtvqz564tk_1_1_ttl/178-4287780-1562044?ie=UTF8&s=pc"> 15v 1A wall wart. </a>
