<h3> Week 3 </h3>
<p> For week 3, we were tasked with creating a Product Design Specification(PDS). The requirements for the PDS were: </p>
<br>
<h4>Executive Summary / Concept of Operations</h4>
<ul>
<li>A brief summary of your device. What does it do? Why?Who uses it? How do they use it? After reading this, the reader should have an understanding of your device and the context in which it's used.</li>
</ul>
<h4>Brief Market Analysis<h4>
<ul>
<li>Who are the intended customers?</li>
<li>What is the competition? Why is your product different?</li>
<li>What price will do you think you can sell this for, and why? (keep it short, we're engineers, not marketing researchers)</li>
</ul>
<h4>Requirements</h4>
<ul>
<li>Requirements are: Abstract, Verifiable, Unambiguous, Traceable, Realistic</li>
<li>Think "10,000 ft" view of what is required. E.g., "must be portable", "must measure voltage but should measure current", must last 1 hour, etc. </li>
<li>Remember, you're defining the requirements, not the solution.</li>
<li>Feel free to use either "must" or "must, should, may"</li>
</ul>
<h4>System Architecture</h4>
<ul>
<li>This is your proposed design, from a high level.</li>
<li>Create a Level 1 block diagram: one block per major section (e.g., processor, input, output, power supply, etc) with interconnections in between them. Label all interconnections. Label all blocks. If it makes sense to put the part number in the block, go ahead.</li>
</ul>
<h4>Design Specification</h4>
<ul>
<li>OK,nowput in the technical details on the design.</li>
<li>A list of bullet points is fine here: What is the sensor? Processor? Actuator? Power? Mechanical design? Firmware? Arduino or no? Development environment</li
</ul>

<h1>Here is our final PDS:</h1><br>
<h3> Executive Summary / Concept of Operations</h3>
<p>Our device is a handheld decibel meter. It measures the loudness/noise level in an enclosed space and determines if it is compliant with OSHA standards (85 dB). It will be used by any technician. It should have an easy to use interface and will use an LED screen to display the decibel level.</p>
<h3>Brief Market Analysis</h3>
<ul>
<li>The intended customers are professionals and organizations that want or need to be compliant with OSHA standards. </li>
<li>There are many competitors in this space. There are large companies like Reed and Grainger as well as tens of smaller companies that sell on Amazon. There are also free and paid apps that use the phone microphone as a decibel meter</li>
<li>The main issues we found are that larger companies only offer very expensive ($100+) decibel meters with multiple features like humidity sensors and temperature sensors that may not be necessary for specialized operations. The cheaper options are plagued with calibration issues as well as the inability to work with higher decibel ranges. The phone apps are limited by the quality of the phone microphone. </li>
<li>Our product is different because it will have high accuracy and a large decibel range but won't be overloaded with unnecessary features that would make it too expensive.</li>
<li>We think this product should be $50 because we estimate this product will cost $30 to produce so we will get $20 in profit.</li>
</ul>
<h3>Requirements</h3>
<ul>
<li>Must be able to function up to 85 dB</li>
<li>Must be portable </li>
<li>Must handle temperatures between 68℉-76℉ (OSHA recommended worksite temperature)</li>
<li>Must have a display</li>
<li>Should measure temperature</li>
<li>May measure brightness</li>
<li>May use a higher fidelity display (like OLED)</li>
</ul>
<h3>System Architecture</h3>
<img src="https://github.com/ECE411group4/ECE-411-Project/blob/main/Images/system_architecture.jpg?raw=true" alt="system Architecture"> 
<h3>Design Specification</h3>
<ul>
<li>Noise sensor with a working range of 0-124 dB</li>
<li>2 by 16 backlit LED display</li>
<li>Arduino NANO Every micro controller</li>
<li>8+ hour battery life</li>
</ul>