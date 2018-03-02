Sensor:
* object ID
* signal range

IOT objects:
* Object ID
* signal range
* signal acceptance list (which objects it can accept the signal from)
* output signal list (which objects it will send signal to)

Human:
* object ID
* Has phone state (if no phone, can only be communicated to by another person)
* tech signal radius
* human signal radius (person to person information spreading)
* tech signal acceptance list
* human signal acceptance list
* remote contact list (Humans that would be texted info even if outside of radius)

--------------------------------------

All IOT objects receive info from sensor if in range. 

10% humans receive sensor signal if within range.

If human start position is in house containing IOT appliance and human has phone. 85% will receive signal, else if start point is outside house 5%. 

Humans without phones must be within other humans range to receive signal, cannot receive signal from sensor or IOT.

Humans have random % (within 50%-95% range) of  reporting signal to other humans in speaking range.

Likelihood of humans being remote contacts is 5%.