
***
# PWM - Pulse Width Modulation on LEDs

In Arduino, PWM to an LED is achieved by the following function:

    analogWrite(Pin, DutyCycle)

<a href="https://www.arduino.cc/en/Tutorial/SecretsOfArduinoPWM"> Secrets of Arduino PWM. </a> Resource used.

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
TBD


