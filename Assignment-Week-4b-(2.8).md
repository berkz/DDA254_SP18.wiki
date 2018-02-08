### **Post-Reading Exercises**    
  
**PART 1: READING PRESSURE**
* After completing the first part of this week's assignment, sub in a Force Sensitive Resistor (FSR) for the LDR in example 5-5.       
* Press on the FSR and read the values in the Serial Monitor.     
* Create a condition in your code so that the LED turns on/off depending on how hard the FSR is pressed.      
* _(Note: For extra FSR info, take a look at 
https://learn.adafruit.com/force-sensitive-resistor-fsr/connecting-to-an-fsr)_  
 
**PART 2: MAGICAL (AKA SERIAL) COMMUNICATION BETWEEN ARDUINO AND PROCESSING**  
* Create a new sketch in Arduino, using [this code](https://github.com/berkz/DDA254_SP18/tree/master/Serial_Arduino_Processing/Arduino_Serial_Write).  
* Upload the Arduino code to your board.    
* Create a new sketch in Processing, using [this code](https://github.com/berkz/DDA254_SP18/tree/master/Serial_Arduino_Processing/Processing_Serial_Read).  
* Follow the instructions (in the code) for assigning a port in the Processing sketch.  
* Run the sketch and press your FSR. You should see an ellipse growing with increased pressure to the FSR.  
* Sub out the FSR for the LDR and run the sketch again.     
    

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////   
  

_**Important notes on using Serial in Arduino:**_  

* Use Serial.println() in your Arduino sketch to print values from Arduino to the Serial monitor in English. This is useful for troubleshooting.  
* Use Serial.write() in your Arduino sketch to send values over the Serial port to use in Processing. It writes with binary data, not readable in English, but readable by Processing.  
* Do not use Serial.println() and Serial.write() at the same time in your sketch.  
* The Arduino Serial Monitor must be closed when Processing is trying to access the Serial port.    

   
//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////     



*AND FINALLY…!*  
  
### **Short Study 2: Sensitive Communications**  

Create a reactive or interactive Processing sketch, using any media (text, sound, image, video, etc.). Integrate input from an FSR, LDR, push button, or another sensor of your choice. Note that, if you use the push button, you will need to modify the code above to read from a digital pin. As with all of these short studies, keep this project small/manageable in scope and strong on concept.
  
Push Arduino and Processing sketches to your GitHub repository, labeled as SS2_Title.

**Due before class on Tuesday, 2/13**   



