The DS1361 has 4 different precisions available, each of which takes a different amount of time to complete. The possible values are as follow:

<table>
 <th>Precision</th>
 <th>Time</th>
 <th>Accuracy</th>
 <tr>
  <td>9</td>
  <td>93.75ms</td>
  <td>0.5°C</td>
 </tr>
 <tr>
  <td>10</td>
  <td>187.5ms</td>
  <td>0.25°C</td>
 </tr>
 <tr>
  <td>11</td>
  <td>375ms</td>
  <td>0.125°C</td>
 </tr>
 <tr>
  <td>12</td>
  <td>750ms</td>
  <td>0.0625°C</td>
 </tr>
</table>


### Example:

    DS1631_Class DS1631; // Create an instance of the DS1631
    ...
    void setup() {
      Serial.begin(SERIAL_SPEED);
      while (!DS1631.begin()) { // Initialize I2C communications
        Serial.println("Unable to find DS1631. Checking again in 3 seconds.");
        delay(3000);
      } // of loop until device is located
      Serial.print("Detected ");
      Serial.print(DS1631.thermometers);
      Serial.println(" DS1631 devices.");
      ...
      for (uint8_t i=0;i<DS1631.thermometers;i++) {
        DS1631.setPrecision(12); // Set to 0.0625°c and 750ms conversion
      } // of for-next each thermometer loop
    } // of setup
    ...