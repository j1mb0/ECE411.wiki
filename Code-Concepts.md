
***
# PWM - Pulse Width Modulation on LEDs

<a href="https://www.arduino.cc/en/Tutorial/SecretsOfArduinoPWM"> Secrets of Arduino PWM. </a> Resource used.

In Arduino, PWM to an LED is achieved by the following function:

    analogWrite(Pin, DutyCycle)


Where Pin is the i/o pin number that the LED is attached to and DutyCycle is a value from 0 to 255, where 0 is 0% and 255 is 100%. Writing a value of 127 gives ~50% duty cycle, or 50% brightness. Remember, these PWM duty cycles happen around ~1000 times a second on the Arduino. That's 1 kHz. If you haven't gotten it yet, that means each millisecond 256 writes happen to the LED. I know, the horse is dead, but it has got be said that the human eye has trouble tracking these kinds of PWM cycles faster than 60 Hz. The LED Cube runs well on about 50 Hz.   

Arduino PWM Duty Cycle has a resolution of 1/255. That means, there are 255 different 'brightness' levels you can set a LED to. 
If you write a DutyCycle value of 1, you get a real duty cycle of ~0.4%.

Examples:

1. DutyCycle = 128: ~50.2% Duty Cycle
2. DutyCycle =  30: ~11.8% Duty Cycle

How does this work?

The concept is simple. DutyCycle of 128 means that out of the 255 times we attempt to turn on the LED, we only turn it on 128 times. Let me inspect the logic behind how this works. 

By using a timer and some comparison logic, you can get very fast PWM writes relative to the clock. The logic is very simple. First, lets look at how the value 255 is represented in binary. 

255 = 1 Byte = FF = 1111 1111

Let me break up that DutyCycle value of 128 in binary into bits with respective weight. 
<table style="width:100%">
<tr><td>Weight:</td><td>1</td><td>2</td><td>4</td><td>8</td><td>16</td><td>32</td><td>64</td><td>128</td></tr>  
<tr><td>Value :</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>1</td></tr>  
<tr><td>BitAdr:</td><td>0</td><td>1</td><td>2</td><td>3</td><td>4</td><td>5</td><td>6</td><td>7</td></tr>  
</table>
Now we have a counter going from 0-255, and some logic that compares the largest weighted bit currently in the counter and writes its respective value in the DutyCycle binary out to the pin. 

So for:

1. CounterValue   1 = <b>1</b>000 0000 = BitAdr 0 = 0  LED OFF
2. CounterValue   5 = 10<b>1</b>0 0000 = BitAdr 2 = 0  LED OFF
3. CounterValue  34 = 0100 <b>1</b>000 = BitAdr 5 = 0  LED OFF
4. CounterValue 128 = 0000 000<b>1</b> = BitAdr 7 = 1  LED ON
5. CounterValue 234 = 0101 011<b>1</b> = BitAdr 7 = 1  LED ON

If this doesn't make any sense, worry not, this is all taken care for us in the Atmega328's PWM Registers!

# Programming the Atmega328 PWM Registers

Atmega328 uses timers for generating PWM signals so that the processor does not have to do any of this. It does this by comparing the current value of the timer to a PWM duty cycle stored in a specific register. While PWM can be achieved on any of the output pins on the Atmega328 only certain pins use the register timer compare method. 

We are using the Timer1 OC1B pin (PB2) to drive the PWM for the LEDs. We want to setup Timer1 as non-inverting 8-bit fast PWM with no pre-scaler (full Fclk). See code for what values were written to the timer configuration registers to achieve this. 

# Interfacing with the SR04
All we need to do is send a 10 us pulse on the TRIG (PD3) and then wait for a rising edge on ECHO (PD2). When we get a rising edge, we start a timer and record the time that PD2 remains high. Inches = time (uS) / 148, very simple math. Let us begin with the desired resolution of the timer. 

## Timers in AVR
The datasheet has a bit steeper of a learning curve than I thought it would. Thankfully, <a href="http://extremeelectronics.co.in/avr-tutorials/avr-timers-an-introduction/"> Extreme Electronics did a good article about it </a>.

Basically, we want a really low resolution. Using our 16 MHz chip we get a clock period of 62.5 nS. Remember this is an 8-bit counter so it will overflow at 255 clock cycles, or 62.5 ns * 255 = 16 uS. This might be a little short. We can use a prescaler value that will give us a coarser resolution. Let us analyze the desired resolution for our timer. 

##  TANGENT Resolution of Timer
The smallest time we need to keep track of is 10 uS, or the pulse out to the TRIG pin.
What is the biggest time we need to keep track of? Well, if we want to measure up to 15 inches away we need to measure a ECHO pulse that is 15*148 = 2220 uS. Whoa! That is quite different resolution wise. If we use an 8-bit timer with a prescalar of 256 we get a resolution of 16 us (.11 inches and for a range of 0 - 4080 us). From the SR04 data sheet the 10uS pulse on TRIG is a minimum value, not a maximum, so this should be fine. There is no need to use a more complex 16-bit timer.  

## Calculating the response time of the lamp.
If we measure a maximum of 15 inches we need at least 2.22 mS to read it. Our requirements state we want a very snappy response time of 10 mS. This means we can take 4 measurements, and average them out to filter out noise, and still have 1.2 mS left to adjust the PWM on the LED Driver, which is PLENTY of time. 

## WHOOPS - We cannot meet 10 mS Requirement
Looking at the data sheet we need to give the SR04 ultrasonic sensor a measurement cycle of 60 mS. This is because we need to wait for the echos to finish before starting another measurement cycle. So if we average 3 values, we get 60 * 3 = 180 ms response time. That should still be fast enough.

## We actually need a 16 bit counter
Since our maximum timer value need to be greater than 60 mS, we need an increased range. If we use a 16 bit timer (2^16 * 16 uS) then we get a range of 0 us - 1 S. Not shabby. I do have our PWM LED attached to Timer 1 however, and I need to address how that will effect the PWM output.

## Update - Need 16 bit counter (Timer1) for PWM_LED output - Use Timer0 for SR04 Interface 
The PWM_LED PWM signal is generated by comparing the timer1 value to the value we put in the OCR1B register. This means we cannot use the 16 bit counter to get the range we need. However, if we use Timer 0 and keep track of how many milliseconds have passed we can overcome the range limitation. This design has been debugged and is now fully functional.  