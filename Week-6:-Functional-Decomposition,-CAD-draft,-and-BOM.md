For week 6, we were tasked with creating an updated schematic, a preliminary layout, a Bill of Materials(BOM), a breadboard prototype, and a functional decomposition. 

<h2>Functional Decomposition</h2>
<img src="https://github.com/ECE411group4/ECE-411-Project/blob/main/Images/functional_decomp.jpg?raw=true" alt="functional decomposition"> 

<h2>The updated schematic</h2>
<img src="https://github.com/ECE411group4/ECE-411-Project/blob/8bae2732f1f2354c9541e8ac1477f7e347562bc5/Images/layout.jpg">

<h2>The 3D view of the preliminary layout</h2>
<img src="https://github.com/ECE411group4/ECE-411-Project/blob/main/Images/3d%20view.png">

<h2>The breadboard prototype video</h2>
<a href="https://www.youtube.com/watch?v=HS13LYgrDMQ">Youtube Link</a>

<h2>BOM</h2>
 <table>
  <tr>
    <th>Count</th>
    <th>part references /th>
    <th>P/NP</th>
    <th>Manufacturer</th>
    <th>Manufacturer PN</th>
    <th>Description</th>
    <th>Supplier</th>
    <th>supplier PN</th>
    <th>each cost</th>
    <th>total cost</th>
  </tr>
  <tr>
    <td>1</td>
    <td>*1</td>
    <td>P</td>
    <td>HiLetgo</td>
    <td>HD44780</td>
    <td>LCD Display Module, 2-lines X 16-characters, DC 5 V</td>
    <td>Amazon</td>
    <td>3/1/1945</td>
    <td>$8.99</td>
    <td>$8.99</td>
  </tr>
  <tr>
    <td>1</td>
    <td>U1</td>
    <td>P</td>
    <td>Arduino</td>
    <td>ABX00028</td>
    <td>Arduino Nano Every Microcontroller</td>
    <td>Arduino</td>
    <td>7630049201477</td>
    <td>$12</td>
    <td>$12</td>
  </tr>
  <tr>
    <td>1</td>
    <td>*2/LightSens</td>
    <td>P</td>
    <td>Ambient</td>
    <td>TEMT6000</td>
    <td>Ambient Light Sensor Breakout</td>
    <td>SparkFun</td>
    <td>BOB-08688</td>
    <td>$4.95</td>
    <td>$4.95</td>
  </tr>
  <tr>
    <td>1</td>
    <td>MIC</td>
    <td>P</td>
    <td>InvenSense</td>
    <td>ICS-40180</td>
    <td>Analog MEMS Microphone Breakout</td>
    <td>SparkFun</td>
    <td>BOB-18011</td>
    <td>$6.95</td>
    <td>$6.95</td>
  </tr>
  <tr>
    <td>1</td>
    <td>U2, U3, U4, U5, U6, U7, U8, U9, U10, U11, U12</td>
    <td>P</td>
    <td>NeoPixel</td>
    <td>SKC6812RV</td>
    <td>NeoPixel 5050 RGB LED with Integrated Driver Chip (10 Pieces)</td>
    <td>AdaFruit</td>
    <td>1655</td>
    <td>$4.50</td>
    <td>$4.50</td>
  </tr>
  <tr>
    <td>1</td>
    <td>C1</td>
    <td>P</td>
    <td>Kemet</td>
    <td>C0805C105Z4VACTU</td>
    <td>1 μF ±10% 16V Ceramic Capacitor X5R 0603</td>
    <td>Digikey</td>
    <td>12AC0624</td>
    <td>$0.07</td>
    <td>$0.07</td>
  </tr>
  <tr>
    <td>1</td>
    <td>D1</td>
    <td>P</td>
    <td>ON Semiconductor</td>
    <td>MBR0520LT1G</td>
    <td>20 V, 500 mA Schottky Diode</td>
    <td>Digikey</td>
    <td>463432</td>
    <td>$0.16</td>
    <td>$0.16</td>
  </tr>
  <tr>
    <td>1</td>
    <td>D2</td>
    <td>P</td>
    <td>Vishay Semiconductors</td>
    <td>SMAJ12A-E3/61</td>
    <td>Transient Voltage Suppressor</td>
    <td>Digikey</td>
    <td>625-SMAJ12A-E3</td>
    <td>$0.43</td>
    <td>$0.43</td>
  </tr>
  <tr>
    <td>1</td>
    <td>R1</td>
    <td>P</td>
    <td>Bourns</td>
    <td>TC33X-2-104E</td>
    <td>100 kΩ Trimmer</td>
    <td>Digikey</td>
    <td>12AC2558</td>
    <td>$0.16</td>
    <td>$0.16</td>
  </tr>
  <tr>
    <td>2</td>
    <td>R2, R3</td>
    <td>P</td>
    <td>Yageo</td>
    <td>RC0805FR-0710KL</td>
    <td>10 kΩ ±1%, 125 mW, 150 V Chip Resistor</td>
    <td>Digikey</td>
    <td>85X1799</td>
    <td>$0.0</td>
    <td>$0.0</td>
  </tr>
  <tr>
    <td>1</td>
    <td>PS1</td>
    <td>P</td>
    <td>RECOM</td>
    <td>R-785.0-1.0</td>
    <td>1.0 Amp SIP3 Single Output</td>
    <td>Digikey</td>
    <td>62X9542</td>
    <td>$8.53</td>
    <td>$8.53</td>
  </tr>
  <tr>
    <td>1</td>
    <td>SW1</td>
    <td>P</td>
    <td>TE Connectivity ALCOSWITCH</td>
    <td>1571563-9</td>
    <td>Tactile switch 0.05 A 24 V</td>
    <td>Digikey</td>
    <td>450-2047-1-ND</td>
    <td>$0.52</td>
    <td>$0.52</td>
  </tr>
  <tr>
    <td>1</td>
    <td>S1</td>
    <td>P</td>
    <td>E-Switch</td>
    <td>EG2208</td>
    <td>Slide Switch DPDT Through Hole, Right Angle, 200 mA 30 V</td>
    <td>Digikey</td>
    <td>EG1941-ND</td>
    <td>$0.94</td>
    <td>$0.94</td>
  </tr>
</table> 
TOTAL: $38.70