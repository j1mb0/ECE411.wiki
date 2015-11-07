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
Best when input voltage is >= output voltage. 


# How to power:

Our requirements quote battery usage. How does the design of our LED array effect the battery...

Let us assume we use a nice <a href="http://www.monoprice.com/Product?p_id=9752&gclid=CjwKEAiA3_axBRD5qKDc__XdqQ0SJAC6lecApnMrjYfJgsY17Ept5_Qg1Y32mPC3rvnCt4ct21slXxoC-Wfw_wcB">2600mAh usb rechargeable backup battery pack </a>. This is quite obviously the easiest and most likely path we will take.

Let us also assume we are using 1W LEDs that use 350 mAh and have a forward voltage drop of 3.6 V.

If we string the LEDs in series, the max current we will draw is 350 mAh. For a 2600 mAh battery, this will last 5.2 hours according to the <a href="http://www.digikey.com/en/resources/conversion-calculators/conversion-calculator-battery-life"> Digikey Battery Life Calculator <a>. At 5V, we can only have 1 LED in series.

Now we if run the LEDs in parallel, the battery life is affected as such:
2 x 350 = 700 mA: 2.6 Hours
3 x 350 = 1050mA: 1.7 Hours
4 x 350 = 1400mA: 1.3 Hours
...
8 x 350 = 2800mA: .65 Hours

Example Setup:
If we want the lamp the run for 30 minutes on the battery charge and produce 800 Lumens, we can use 8 very simple PWM controlled constant current source driven LEDs in parallel off of the 5 V output from the battery. Because 5 V leaves 1.4 V leftover after the forward voltage drop, there will be a considerable drop in efficiency as this voltage gets dissipated across the MOSFET. There are ways to compensate for this.

Now, let us assume the same LEDs but we use 2 x 18650 3.7 V 2600mAh batteries in series. This results in 7.4 V 2600 mAh. The immediate benefit of this setup is that we gain the ability to have 2 LEDs in series. 
      

