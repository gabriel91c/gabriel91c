<a name="top"></a>
<img src="assets/knight.svg" width="100%" alt="Gabriel Chirinciuc — AI Agent Engineering and Edge AI &amp; Robotics Engineer">

<p align="center">
<a href="#about"><img width="19%" src="assets/about.svg" alt="About Me"></a>
<a href="#education"><img width="19%" src="assets/education.svg" alt="Education"></a>
<a href="#projects"><img width="19%" src="assets/projects.svg" alt="Projects"></a>
<a href="#stack"><img width="19%" src="assets/stack.svg" alt="Tech Stack"></a>
<a href="#contact"><img width="19%" src="assets/contact.svg" alt="Contact"></a>
</p>

<a name="about"></a>

## About Me

<p>Hi, I’m Gabriel. My main focus is <strong>AI Agent Engineering</strong>. I’m interested in how an assistant turns a request into a sequence of decisions. What does it need to look up? Which tool should it call? When should it ask a follow-up question?</p>

<p>I built a voice and text shopping assistant that searches a product catalog and recommends items. The part I enjoy most is connecting the conversation to real data. My next step is to test whether an agent picks the right tool and respects constraints like a shopper’s budget when the catalog changes.</p>

<p><strong>Databases are a big part of my work.</strong> I have extensive experience with SQL and relational databases, including PostgreSQL, MySQL Server and SQLite. I’ve also worked with Redis, Apache Cassandra and Elasticsearch. In my <a href="https://github.com/gabriel91c/Railway-connected-to-database">Railway Database application</a>, I used SQL joins and filters to explore railway data in a C# desktop interface. For my shopping assistant, I made product data searchable through an API.</p>

<p>I’ve also taught Python and robotics. On the hardware side, I use computer vision and microcontrollers to turn camera and sensor input into physical movement. My next Edge AI goal is to recognize gestures directly on an ESP32.</p>

<a name="education"></a>

## Education

<table><tr>
<td width="50%" valign="top"><sub>UNIVERSITY · IN PROGRESS</sub><h3>Artificial Intelligence</h3><p>I’m currently studying artificial intelligence at university. In my projects, I explore how AI assistants use data and how computer vision models interpret images.</p></td>
<td width="50%" valign="top"><sub>COLLEGE</sub><h3>Database Administration</h3><p>I studied database administration in college. I use that foundation to organize product catalogs, write SQL queries and build applications that retrieve data.</p></td>
</tr></table>

<a name="projects"></a>

## Selected Projects

<img src="assets/agents.svg" width="100%" alt="01 / AI Agent Engineering &amp; Computer Vision">

<details><summary><b>Real-Time Product Assistant</b></summary><p>Ask for affordable protein products by voice or text. The assistant interprets the request, searches the catalog and filters recommendations by category and price.<br><a href="https://github.com/gabriel91c/Real-Time-AI-Assistant-Product-Recommender">View on GitHub ↗</a></p></details>

<details><summary><b>Facial Recognition System</b></summary><p>Collect 30 labeled face samples per participant, train an OpenCV LBPH model and predict an ID or return an unknown result. Training and prediction have been checked on synthetic data.<br><a href="https://github.com/gabriel91c/facial-recognition-system">View on GitHub ↗</a></p></details>

<details><summary><b>YOLO11n Object Detection</b></summary><p>Run a pretrained YOLO11n network on video frames and overlay detections with OpenCV. The video loop was tested with mocks. Inference with the model weights still needs verification. <br><em>Local prototype</em></p></details>

<details><summary><b>AI Virtual Paint</b></summary><p>Track a fingertip with MediaPipe and draw directly over a live webcam feed using OpenCV.<br><a href="https://github.com/gabriel91c/ai-virtual-paint">View on GitHub ↗</a></p></details>

<details><summary><b>Monocular Distance Estimation</b></summary><p>Calibrate a webcam with an ArUco marker at a known distance, then estimate depth from the apparent width of the same target.<br><a href="https://github.com/gabriel91c/distance-estimation">View on GitHub ↗</a></p></details>

<details><summary><b>Color Object Tracking</b></summary><p>Tune an HSV filter in real time and track the largest matching contour while rejecting dark or low-saturation pixels.<br><a href="https://github.com/gabriel91c/color-object-tracking">View on GitHub ↗</a></p></details>

<details><summary><b>Intent Classification Chatbot</b></summary><p>Train a Naive Bayes classifier on labeled phrases to distinguish greetings from farewells in a terminal conversation.<br><a href="https://github.com/gabriel91c/ai-chatbot">View on GitHub ↗</a></p></details>

<img src="assets/robotics.svg" width="100%" alt="02 / Edge AI &amp; Robotics Engineer">

<details><summary><b>ESP32 Gesture Recognition · TinyML</b></summary><p>Record labeled motion samples with an MPU6050 and use an Edge Impulse classifier to trigger hardware outputs. The data collector compiles. Inference requires a separately trained model.<br><a href="https://github.com/gabriel91c/esp32-ai-gesture-recognition">View on GitHub ↗</a></p></details>

<details><summary><b>Face Tracking Robot</b></summary><p>Convert the position of the largest face in a webcam frame into pan and tilt angles for two Arduino-controlled servos.<br><a href="https://github.com/gabriel91c/face-tracking-robot">View on GitHub ↗</a></p></details>

<details><summary><b>Arduino Radar</b></summary><p>Sweep an ultrasonic sensor over an arc with a servo and plot obstacle positions in real time using Processing.<br><a href="https://github.com/gabriel91c/arduino-radar">View on GitHub ↗</a></p></details>

<details><summary><b>ESP32 Smart Home Security</b></summary><p>Arm a motion alarm remotely with Blynk, receive motion events and display the current state on an I2C LCD.<br><a href="https://github.com/gabriel91c/esp32-smart-home-security">View on GitHub ↗</a></p></details>

<details><summary><b>Bluetooth Vision Traffic Light</b></summary><p>When OpenCV detects a face, it sends a Bluetooth signal to an Arduino Uno. The miniature traffic light switches from green to yellow and then red.<br><a href="https://github.com/gabriel91c/bluetooth-vision-traffic-light">View on GitHub ↗</a></p></details>

<details><summary><b>AVR Register Programming</b></summary><p>Explore 12 programs that control ATmega328P input and output pins directly through registers, including a seven-segment display driver.<br><a href="https://github.com/gabriel91c/avr-register-programming">View on GitHub ↗</a></p></details>

<details><summary><b>Custom Arduino PCB</b></summary><p>Follow the schematic and PCB layout of an Arduino-compatible board, from the power supply and microcontroller to the USB-to-UART interface.<br><a href="https://github.com/gabriel91c/custom-arduino-pcb">View on GitHub ↗</a></p></details>

<a name="stack"></a>

## Tech Stack

<table>
<tr>
<td width="50%" valign="top"><strong>Languages &amp; Markup</strong><p><code>Python</code> <code>SQL</code> <code>C++</code> <code>C#</code> <code>TypeScript</code> <code>JavaScript</code> <code>HTML</code> <code>CSS</code> <code>Markdown</code> <code>Processing</code> </p></td>
<td width="50%" valign="top"><strong>Databases &amp; Search</strong><p><code>PostgreSQL</code> <code>MySQL Server</code> <code>SQLite</code> <code>Redis</code> <code>Apache Cassandra</code> <code>Elasticsearch</code> <code>psycopg2</code> </p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>AI &amp; Computer Vision</strong><p><code>scikit-learn</code> <code>NumPy</code> <code>SymPy</code> <code>OpenCV</code> <code>MediaPipe</code> <code>Ultralytics YOLO</code> <code>ArUco</code> </p></td>
<td width="50%" valign="top"><strong>Backend &amp; Data Pipelines</strong><p><code>FastAPI</code> <code>Django</code> <code>Requests</code> <code>Beautiful Soup</code> <code>JSON</code> <code>CSV</code> <code>ETL</code> </p></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Tools &amp; Automation</strong><p><code>Pytest</code> <code>PyAutoGUI</code> <code>pySerial</code> <code>Git</code> <code>GitHub</code> <code>Mermaid</code> </p></td>
<td width="50%" valign="top"><strong>Embedded &amp; Hardware</strong><p><code>ESP32</code> <code>Arduino</code> <code>AVR</code> <code>MPU6050</code> <code>HC-SR04</code> <code>DHT11</code> </p></td>
</tr>
</table>

<a name="contact"></a>

## Contact

<a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=gabriel.chirinciuc.91%40gmail.com">Gmail ↗</a> · <a href="https://www.linkedin.com/in/gabriel-chirinciuc-aab590339">LinkedIn ↗</a> · <a href="https://github.com/gabriel91c">GitHub ↗</a> · <a href="#top">↑ Back to top</a>
