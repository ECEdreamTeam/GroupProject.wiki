# MASTER UNIT CODE

Here is the code for the master unit. In this code, you will be able to follow along with the comments to understand each function of the master unit. However, this code was in charge of the keypad that contained a locked and unlocked code. This was hard coded because the keypad was minimized to a 3x3 pad with numbers ranging from 1-9, which left out the any symbols and 0. This code also included the RF24 receiver that collected in data from three different sources(pipes). Finally, this code created an algorithm for the alarm system. It constantly collected data from three other RF transmitters and was able to detect how many were receiving abnormal motion and which positions were idle. From here, the algorithm in this code asked for two positions to send data the recognized motion and sounded the alarm. 

    //This code is uploaded to the master unit of the JAAZ security system
    //ECE387
    //Group Project
    /*
     * Jake Brumfield
     * Amanda Ryerse
     * Ashley Youngwirth
     * Zane Shreve
      */

    //Import required libraries, including built-in SPI and Servo libraries
    #include <SPI.h>
    #include "RF24.h"
    #include <Servo.h>

    //-----------------KEYPAD STUFF
     #include <Keypad.h>
    //Define the codes to lock/unlock the system
    char* locks = "8675";
    char* unlocks = "5399";

    //Variables to keep track of the keypad's entered code
    int position = 0;
    int pos2 = 0;
    boolean checker = false;
    boolean isLocked = false;

    //Setup up the keypad design (using only numbers 1-9)
    const byte rows = 3;
    const byte cols = 3;
    char keys[rows][cols] = {
      {'1','2', '3'},
      {'4','5', '6'},
      {'7','8', '9'}
     };
    //Declare the pins for the keypad
    byte rowPins[rows] = {0,8,7};
    byte colPins[cols] = {4,3,2};

    //Instantiate the keypad
    Keypad keypad = Keypad(makeKeymap(keys),
                           rowPins, colPins,
                           rows, cols);
  
    //--------------RF24 STUFF-------------------------

     //Attachment to SPI bus is implicit:
     //RF24 SCK to Pin 13
     //RF24 MOSI to Pin 11
    //RF24 MISO to Pin 12

    //RF24 VCC to 3.3 V
    //RF24 gnd to gnd

    //Attach the RF24 module control pins 
    RF24 radio(9, 10);


    //Set addresses for communication pipes (same as transmitter)
    const uint64_t pipe1 = 0xE8E8F0F0E1LL;
    const uint64_t pipe2 = 0xE8E8F0F0E2LL;
    const uint64_t pipe3 = 0xE8E8F0F0E3LL;

    //Int to hold data values to pass along
    int data;

    //Boolean values for flags
    bool caution = false;
    bool threat = false;


    void setup() {
    //Serial monitor for debugging purposes
    Serial.begin(9600);

    pinMode(6, OUTPUT);

    //Activate the RF24
    radio.begin();
    //Communicate on an open channel (same as transmitter)
    radio.setChannel(108);
    //Tell the RF234 we're going to be receiving on three pipes
    radio.openReadingPipe(1,pipe1);
    radio.openReadingPipe(2, pipe2);
    radio.openReadingPipe(3, pipe3);
    //Begin receiving
    radio.startListening();

    //Start the keypad as unlocked
    setLocked(false);
    }

    void loop() {    
    //See what has been typed into the keypad
    checkKeyPad();

    //If the keypad is locked (system is active)
    if (isLocked) {
      //Only enter this section of code if there is data to read                                 
      if (radio.available()) {                           
      //Receive the data from the transmitter
      radio.read(&data, sizeof(data));

      //Print the received data (for debugging)
      Serial.println(data);

      //Check the data that has been read in
      switch (data) {
        //ultrasonic #1 is not detecting
        case 0:
          caution = false;
          threat = false;
          break;
        //ultrasonic #1 is detecting
        case 1:
          caution = true;
          threat = false;
          break;
        //ultrasonic #2 is not detecting
        case 2:
          caution = false;
          threat = false;
          break;
        //ultrasonic #2 is detecting  
        case 3:
          caution = true;
          threat = false;
          break;
        //PIR is not detecting
        case 4:
          threat = false;
          break;
        //PIR is detecting
        case 5:
          //Check the caution flag
          if (caution){
            threat = true;
           }
           break;
       }
     }

    //Sound the alarm is the threat flag is high
       if (threat){
        tone(5, 3000, 2000);
        }
    
      }
    }


    //Method to check keypad input
    void checkKeyPad() {
      char key = keypad.getKey();
      Serial.print(key);
  

    //Keeps track of the latest entered key
     if (key == locks[position])
       position++;

    //Advance the keypad if the next entered key is correct
     if (key == unlocks[pos2])
       pos2++;

    //If lock code has been entered correctly, lock the system
    if (position == 4) {
       checker = true;
       setLocked(true);
       position = 0;
    }

    //If unlock code has been entered correctly, unlock the system
    if (pos2 == 4){
      setLocked(false);
      checker = false;
      pos2 = 0;
    }
  
      delay(50);
    }

    //Locks the system
    void setLocked(int locked){
    //if true, system is locked
     if (locked) {
       Serial.println("LOCKED!");
       isLocked = true;
      }
    //otherwise, system is unlocked
     else {
      Serial.println("UNLOCKED!");
      isLocked = false;
      }
    }

# PIPE 1 CODE

Here in pipe 1, the code worked with the ultrasonic sensor that send data through the RF24. Pipe 1 also included data that was sent over to another arduino to recognize if the door was open or not. This code was specifically hard coded and customized for the house in which JAAZ was demoed in. The door was approximately 4 feet away from the sensor. The code constantly was sending data through the RF transmitter and to the other micro controller that was in charge of the LCD display. 

    #include <SPI.h>
    #include "RF24.h"

    RF24 radio(7,8);

    const uint64_t pipe1 = 0xE8E8F0F0E1LL;
    const int trigPin = 4;
    const int echoPin = 5;

    int data;
    int doorPin = 3;


    void setup() {
      Serial.begin(9600);
      radio.begin();
      radio.setChannel(108); 
      radio.openWritingPipe(pipe1); 
      pinMode(trigPin, OUTPUT);
      pinMode(echoPin, INPUT);
      pinMode(doorPin, OUTPUT);
    }

    void loop() {
      long duration, inches, cm;
  
      digitalWrite(trigPin, LOW);
      delayMicroseconds(2);
      digitalWrite(trigPin, HIGH);
      delayMicroseconds(10);
      digitalWrite(trigPin, LOW);

      duration = pulseIn(echoPin, HIGH);
      inches = microsecondsToInches(duration);

      if (inches < 56 && data == 1){
         data = 1;
     
      Serial.print(inches);
      Serial.print("in, ");
      Serial.print(data);
      Serial.print(" data");
      Serial.println();
      digitalWrite(doorPin, HIGH);

      delay(100);

      }
   
      else if (inches < 56 && data !=1){
        data = 1;
    
      radio.write(&data, sizeof(data)); 
      Serial.print(inches);
      Serial.print("in, ");
      Serial.print(data);
      Serial.print(" data");
      Serial.println();
      digitalWrite(doorPin, HIGH);

      delay(100);

      }
      else if (inches >= 56 && data !=0){
        data = 0;
    
      radio.write(&data, sizeof(data));
      Serial.print(inches);
      Serial.print("in, ");
      Serial.print(data);
      Serial.print(" data");
      Serial.println();
      digitalWrite(doorPin, LOW);

      delay(100);

      }
      else{
        data = 0;
   
      Serial.print(inches);
      Serial.print("in, ");
      Serial.print(data);
      Serial.print(" data");
      Serial.println();
      digitalWrite(doorPin, LOW);

      delay(100);
      }
  
    }

     long microsecondsToInches(long microseconds)
    {
      return microseconds / 74 / 2;
    }

# LCD CODE

Here is the code for the LCD in the JAAZ system. This code was specifically coded to display when the door was open or closed. The code received data from Pipe 1 and then displayed the appropriate information to the home owner. 


    #include <LiquidCrystal.h>

    // initialize the library with the numbers of the interface pins
    LiquidCrystal lcd(7, 9, 5, 4, 3, 8);

    int pin = 2;

    void setup() {
      Serial.begin(9600);
      pinMode(pin, INPUT);
      // set up the LCD's number of columns and rows: 
      lcd.begin(16, 2);  
    }

    void loop() {
  
      Serial.println(digitalRead(pin));
  
      if (digitalRead(pin)==1 ){
        lcd.clear();
        lcd.print("Door Open");
      }
 
      else if (digitalRead(pin) == 0) {
        lcd.clear();
        lcd.print("Door Closed");
      }
    }

# PIPE 2 CODE

Here in Pipe 2, we coded the PR sensor to detect abnormal heat motion. This code included an LED, PR sensor, RF communication, and a timer. The LED was coded to turn on when there was motion detected by the PR sensor. It would then start a timer and wait to send the data over to the Master Unit through the RF transmitter. 

    ///#include <elapsedMillis.h> // timer library
    #include <SPI.h> // needed in Arduino 0019 or later
    #include "RF24.h"

    //Attachment to SPI bus is implicit:
    //RF24 SCK to Pin 13
    //RF24 MOSI to Pin 11
    //RF24 MISO to Pin 12

    //RF24 VCC to 3.3 V
    //RF24 gnd to gnd

    //Attach the RF24 module control pins to 9 & 10
    RF24 radio(7,8);


    //Set an address for a communication pipe (same as receiver)
    //const uint64_t pipe1 = 0xE8E8F0F0E1LL;
    const uint64_t pipe2 = 0xE8E8F0F0E2LL;

    int data;                     //Int array to hold data values to pass along
    int ledPin = 4;                // choose the pin for the LED
    int inputPin = A0;               // choose the input pin (for PIR sensor)
    int pirState = LOW;             // we start, assuming no motion detected
    int val = 0;                    // variable for reading the pin status
    //const int buzzer = 2;           // buzzer to arduino digital pin 2
    int counter = 0;                // counter starts at zero
    int motiontime = 0;             // time of motion
    int flag = 0;                   // this keeps track of the time and whether motion is detected or not

    void setup() {
      pinMode(ledPin, OUTPUT);      // declare LED as output
      pinMode(inputPin, INPUT);     // declare sensor as input
      // pinMode(buzzer, OUTPUT); // Set buzzer - pin 2 as an output
      Serial.begin(9600);

      //Activate the RF24
      radio.begin();
      //Communicate on an open channel (same as receiver)
      radio.setChannel(108); 
      //Tell the RF24 we're going to be transmitting
      //Open pipe2 for Amanda's arduino
      radio.openWritingPipe(pipe2);

    }

    void pir(){
      val = analogRead(inputPin);  // read input value
      //Serial.println(val);
      if (val > 200) {            // check if the input is HIGH
        digitalWrite(ledPin, HIGH);  // turn LED ON

        if(flag == 0)
       {
          counter = 0;
        }
    
       flag = 1;

    // option to implement a timer
    //alarm only sounds if the motion has been detected for 30 seconds or more
      if (counter >= 30 && flag ==1 ){ 
 
    //    tone(buzzer, 1000); // Send 1KHz sound signal...
    //    delay(100);        // ...for 1 sec
    //    noTone(buzzer);     // Stop sound...
    //    delay(100);        // ...for 1sec

     }

        if (pirState == LOW) 
        {
          // we have just turned on
          Serial.println("Motion detected!");
          // We only want to print on the output change, not state
          pirState = HIGH;
          data = 5; //motion output
        }
      } 
      else
      {
        digitalWrite(ledPin, LOW); // turn LED OFF

        if(flag == 1)
        {
            motiontime = counter - 8;
        }

        flag = 0;
    
          if(pirState == HIGH)
          {
          // we have just turned of
          Serial.println("Motion ended!");
          // We only want to print on the output change, not state
          pirState = LOW;
          data = 4; //no motion output
        }
      }
    delay(800);
      counter = counter + 1;
      Serial.println(counter);
    }

    void loop () {
      pir(); // runs the PIR function
      radio.write(&data, sizeof(data)); //sends data to master unit
  
    }

# PIPE 3 CODE

Here is Pipe 3 code that was responsible for an ultrasonic sensor, servo motor, and RF24 transmitter. This code was able to detect abnormal motion according to the distance picked up by the ultrasonic sensor and the angle of the servo motor. If the angle of the servo motor did not pair up with a specific range given by the ultrasonic sensor, a counter would start. If the counter would reach to a value, the code was designed to send data through the RF transmitter to the Master Unit.


    // Ultra Sonic Sensor Code (PIPE 1 & PIPE 3)
    // Names: Ashley Youngwirth, Zane Shreve, Amanda Ryerse, Jake Brumfield
    // Project: JAAZ home security system
    // Source Code: PIPE 3

    #include <SPI.h>
    #include "RF24.h"
    #include <Servo.h> 

    //Attachment to SPI bus is implicit:
    //RF24 SCK to Pin 13
    //RF24 MOSI to Pin 11
    //RF24 MISO to Pin 12

    //RF24 VCC to 3.3 V
    //RF24 gnd to gnd`

    //Attach the RF24 module control pins to 7 & 8
    RF24 radio(7,8);

    // Servo Motor variable
    Servo motor; 
    int state = 0;
    int theta = 21;


    // Set an address for a communication pipe (same as receiver)
    const uint64_t pipe1 = 0xE8E8F0F0E1LL;
    const uint64_t pipe2 = 0xE8E8F0F0E2LL;
    const uint64_t pipe3 = 0xE8E8F0F0E3LL;

    // UltraSonic pins
    int trig = 4;
    int echo = 3;

    // value will be sent through RF transmitter
    int data;

    int detect = 0;

    long duration, inches;

    void setup() {
  
      // initialize serial communication:
      Serial.begin(9600);

      radio.begin();

      motor.attach(10);
      //Communicate on an open channel (same as receiver)
      radio.setChannel(108);

      //Tell the RF24 we're going to be transmitting

      //Open pipe1 for Ashley's arduino
      //radio.openWritingPipe(pipe1); 
      //Open pipe2 for Amanda's arduino
      //radio.openWritingPipe(pipe2);

      //Open pipe3 for Jake's arduino
       radio.openWritingPipe(pipe3);

      //Open pipe4 for LCD screen
      //radio.openWritingPipe(pipe4);
    }

    void moveServo(){
      // Checks the position and changes states
       if (theta <= 20)
           state = 0;
    
       if (theta >= 160)
           state = 1;

      // Checks the state and moves the position of the servo motor
       if (state == 0)
           theta = theta+1;
    
       if (state == 1)
           theta = theta-1;

      // Moves the motor
      motor.write(theta);

    }

    void loop() {

  
      pinMode(trig, OUTPUT);              // 4 pin ultraSonic sensor
      //pinMode(ultra, OUTPUT);           // 3 pin ultraSonic sensor
      digitalWrite(trig, LOW);            // 4 pin ultraSonic sensor
      //digitalWrite(ultra, LOW);         // 3 pin ultraSonic sensor
      delayMicroseconds(5);
      digitalWrite(trig, HIGH);           // 4 pin ultraSonic sensor
      //digitalWrite(ultra, HIGH);        // 3 pin ultraSonic sensor
      delayMicroseconds(5);
      digitalWrite(trig, LOW);            // 4 pin ultraSonic sensor
      //digitalWrite(ultra, LOW);         // 3 pin ultraSonic sensor

      pinMode(echo, INPUT);               // 4 pin ultraSonic sensor
      //pinMode(ultra, INPUT);            // 3 pin ultraSonic sensor
  
      duration = pulseIn(echo, HIGH);       // 4 pin ultraSonic sensor
      //duration = pulseIn(ultra, HIGH);   //3 pin ultraSonic sensor

      // Converts the duration of pings into inches
      inches = toInches(duration);

      // Moves the servo Motor
       moveServo();

    
      // Checks to see if if there is an object within 10 inches.
  
      // Object is still being picked up
        if (inches < 15 && detect < 7){
          data = 3;
          detect++;
     
        }
    
       // Object is detected for the first time
         else if (inches < 15  && detect >= 7){
          detect++;
          data = 3;
          radio.write(&data, sizeof(data));
        }
      
       // No objects are detected
        else if (inches >= 15 && detect < 7){
          data = 2;
          detect = 0; 
        }
      
      // Object is not detected for the first time since an object
      // has been detected or the alarm has been locked.
        else{
          data = 2;
          radio.write(&data, sizeof(data));
          detect = 0;

        }
  
      displaySerial();
  
  
    }
    // TESTING PURPOSES ONLY
    void displaySerial(){
    
        Serial.print(inches);
        Serial.print("in, ");
        Serial.print(data);
        Serial.print(" data, ");
        Serial.print(theta);
        Serial.print(" angle, ");
        Serial.print(detect);
        Serial.print(" detect");
        Serial.println();
        delay(100);
    }

    // Method that converts the time of the pings to inches. 
    long toInches(long microseconds) {return microseconds / 74 / 2;}