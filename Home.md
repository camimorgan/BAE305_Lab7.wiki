# Laboratory Report for Lab 7 of BAE305 Spring 2026

# Lab 7 – There’s an App for That: App Development

By: Evie Hamilton and Cami Morgan

Submitted March 23, 2026

# Introduction

The purpose of this lab was to learn about making a program, or "app", for mobile devices. More specifically, we were tasked with creating an app to serve as a remote control for our SparkFun Robot car. This lab enabled us to learn about developing a program that will control the robot via serial communications. This app method allows the same functions for the robot to be performed, however it is much easier for the user to understand and control. 

# Materials

• A Computer running Arduino IDE

• Chrome Browser

• A smartphone running an Android OS with the MIT AI2 Companion app installed

• SparkFun Inventor’s kit

• A RedBoard

• Ultrasonic sensor

• Two motors

• Motor Driver

• Battery pack

• A cable/adaptor to connect the smartphone to the RedBoard

• An HC-05 Bluetooth UART Module

# Methods

Task: Assemble and Test Robot

Assembly: Once we tested each speed and function (right, left, forward, backward, stop), we determined no change to our previous code was necessary. We then attached the wheels to both motors and determined the appropriate orientation for the motors to be glued to the bottom of the robot. To glue them together, we cut the sticky Velcro strips provided in the SparkFun kit and stuck the motors to the bottom of the setup. Next, we clipped a binder clip to the bottom of the robot to reduce dragging of the bottom of the circuit board. We also glued the battery pack to the bottom of the robot, making sure the battery would not hit the ground when the robot was running.

Tests: Prior to assembling the robot car, we used the code from last week (see the Results section for additional details) to make sure our robot car still performed each desired function correctly.

Task: Develop App for Robot

Assembly: After logging into the App Inventor web-based tool, we created a new project and began to build our app. We made sure to initialize the serial communications and display any communication received from the Arduino. We referred to the provided App Inventor block sequence from the lab manual (Lab 7 Figure 1) as we created our app. In Figure 2, our programming blocks can be seen from the app for this Task. We had the background color change at different stages of the initialization process. In addition, we included a dial to allow the user to choose a speed between 70 (our found minimum value) and 255. We also created individual buttons corresponding with each function of the car: forward, backward, right, left, and stop.

Tests: We tested our app with Dr. Jarro to make sure it correctly performed the desired functions of the robot car. We were able to successfully move the dial to change the car's speed and press a button corresponding with forward, backward, right, left, and stop.

Task: Control Robot Wirelessly Using Bluetooth

Assembly: We added the Bluetooth component to our previous circuit, referring to the schematic in the lab manual (Lab 7 Figure 2). We included a 1kΩ-2kΩ voltage divider. We included the lines of code provided in the lab manual (Lab 7 Figure 3, Figure 4, and Figure 5). We also modified the brackets for the if statement "if(SerialAvailable()>0)" so that our direction conditionals still run even if there is no serial communications. After saving our previous app, we then created a new copy to edit to then add the object BluetoothClient, allowing us to send data via Bluetooth. We added the lines of code provided in the lab manual (Lab 7 Figure 6), and referred to the figures at the end of the lab manual (Lab 7 Figure 7 and Figure 8) when adding additional programming blocks to enable Bluetooth control. We replaced the individual buttons with a List Picker dropdown, so we needed to alter the programming blocks for the commands forward, backward, right, left, and stop. Within the Results section, our code can be found under Code 1, and our programming blocks for this task can be found in Figure 3.

Tests: We then needed to confirm with Dr. Jarro that the Bluetooth enabling aspect of our code functioned properly, but this was something we were unable to do in the allotted lab period time.

# Results

Task: Assemble and Test Robot

Using the same set up and code from the previous lab (Code 2 from https://github.com/camimorgan/BAE305_Lab6/wiki), we made sure our robot could still follow all the commands correctly, and it did. It moved forward, backward, right, and left based on what direction we told it to move, and it moved with various speeds that we input as well. 

Task: Develop App for Robot

<img width="665" height="765" alt="image" src="https://github.com/user-attachments/assets/2c1dd91c-8fce-413a-a001-0ede8488deaa" />

_Figure 1: App Interface_

<img width="633" height="853" alt="image" src="https://github.com/user-attachments/assets/ebc9fa93-23fd-4d2c-af64-31a9978545ec" />


<img width="507" height="858" alt="image" src="https://github.com/user-attachments/assets/3867818d-2438-4b81-b2bd-d848bfcec062" />

_Figure 2: Block Code to Control Robot_

On the interface we added buttons to start running the code, directions that the robot can move, and one that will stop the robot. We also added a slider that controls the speed with which the robot can move. For our block code we first connected our blocks to the rest of our system, allowing them to control the serial communications. Then we used "when do" blocks, similar to "if then" statements in a regular code, to control what happens when you move the slider and press each button. One thing that is important to note is that in our code in Arduino IDE when it asks for the user to input the letter for direction and number for speed, there is a space between the letter and number. Therefore, this is why you see the blank space
" " within the "when do" blocks. After setting all of this up, we were able to test our app on an Android phone and were able to control the robot successfully. 

Task: Control Robot Wirelessly Using Bluetooth

<img width="784" height="891" alt="image" src="https://github.com/user-attachments/assets/2f068976-c2b8-48bc-9443-fe352919f0cc" />


<img width="538" height="829" alt="image" src="https://github.com/user-attachments/assets/7abf0ba3-d286-47dd-b06f-a9534f10239e" />

_Figure 3: Block Code to Control Robot with Bluetooth_


**Code 1**

```
//the right motor will be controlled by the motor A pins on the motor driver
const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor
const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor
const int PWMA = 11;            //speed control pin on the motor driver for the right motor

//the left motor will be controlled by the motor B pins on the motor driver
const int PWMB = 10;           //speed control pin on the motor driver for the left motor
const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor
const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor

int switchPin = 7;             //switch to turn the robot on and off

const int driveTime = 20;      //this is the number of milliseconds that it takes the robot to drive 1 inch
                               //it is set so that if you tell the robot to drive forward 25 units, the robot drives about 25 inches

const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree
                               //it is set so that if you tell the robot to turn right 90 units, the robot turns about 90 degrees

                               //Note: these numbers will vary a little bit based on how you mount your motors, the friction of the
                               //surface that your driving on, and fluctuations in the power to the motors.
                               //You can change the driveTime and turnTime to make them more accurate

String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)
String Speed;               //the distance to travel in each direction

const int trigPin = 6;
const int echoPin = 7;

  float duration, distance;
#include <SoftwareSerial.h>

SoftwareSerial mySerial(2, 3); // HC-05 Tx connected to Arduino #2 & HC-05 Rx to Arduino #3

const byte numChars = 16;       
char receivedChars[numChars];  // an array to store the received data
char tempChars[numChars];

char botDir[numChars] = {0};         // char type variable for the direction of the robot
int botSpeed = 0;           //stores the speed of the whole robot
boolean newData = false;
/********************************************************************************/
void setup()
{
  pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped

  //set the motor control pins as outputs
  pinMode(AIN1, OUTPUT);
  pinMode(AIN2, OUTPUT);
  pinMode(PWMA, OUTPUT);

  pinMode(BIN1, OUTPUT);
  pinMode(BIN2, OUTPUT);
  pinMode(PWMB, OUTPUT);

  //Serial.begin(9600);           //begin serial communication with the computer

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
  
  mySerial.begin(9600);       //Default Baud Rate for software serial communications

  //prompt the user to enter a command
  Serial.println("Enter a direction followed by a speed.");
  Serial.println("f = forward, b = backward, r = turn right, l = turn left, s = stop");
  Serial.println("Example command: f 200");
  Serial.println("speed options: for slow speed enter 85, for medium speed enter 170, for fast speed enter 255, for stop enter 0");
}

/********************************************************************************/
void loop()
{
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  //Serial.print("Distance: ");
  //Serial.println(distance);
  delay(100);

  if (distance > 10)
  {                                                     //if the switch is in the ON position
   recvWithEndMarker();                    // Calls a function to check the software serial port
    if (newData == true)                    // Any new data from the software serial port?
    {
      strcpy(tempChars, receivedChars);    // Creates a copy of the received data
      parseData();                         // Call to a function that parses the received Data
      botDirection = botDir;               // Assigns the direction received via softweare serial port
      TheSpeed = botSpeed;               // Assigns the speed received via softweare serial port
      newData = false;                     // Reset the new data flag
      Serial.println(botDirection);        // Print new direction and speed
      Serial.println(motorSpeed);
    }
    if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard
    {
      botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space
      Speed = Serial.readStringUntil(' ');           //read the characters in the command until you reach the second space
      int TheSpeed = Speed.toInt();                   //changes TheSpeed from a string to an integer 

      //print the command that was just received in the serial monitor
      Serial.print(botDirection);
      Serial.print(" ");
      Serial.println(Speed.toInt());

      if (botDirection == "f")                         //if the entered direction is forward
      {
        rightMotor(TheSpeed);                                //drive the right wheel forward
        leftMotor(TheSpeed);                                 //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "b")                    //if the entered direction is backward
      {
        rightMotor(-TheSpeed);                               //drive the right wheel forward
        leftMotor(-TheSpeed);                                //drive the left wheel forward
        //delay(driveTime * distance.toInt());            //drive the motors long enough travel the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "r")                     //if the entered direction is right
      {
        rightMotor(-TheSpeed);                               //drive the right wheel forward
        leftMotor(TheSpeed);                                 //drive the left wheel forward
       // delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "l")                   //if the entered direction is left
      {
        rightMotor(TheSpeed);                                //drive the right wheel forward
        leftMotor(-TheSpeed);                                //drive the left wheel forward
        //delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
      else if (botDirection == "s")                     //if the entered direction is right
      {
        rightMotor(0);                               //drive the right wheel forward
        leftMotor(0);                                 //drive the left wheel forward
       // delay(turnTime * distance.toInt());             //drive the motors long enough turn the entered distance
        //rightMotor(0);                                  //turn the right motor off
        //leftMotor(0);                                   //turn the left motor off
      }
    }
  }
  else
  {
    rightMotor(0);                                  //turn the right motor off
    leftMotor(0);                                   //turn the left motor off
  }
}
/********************************************************************************/
void rightMotor(int motorSpeed)                       //function for driving the right motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(AIN1, HIGH);                         //set pin 1 to high
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(AIN1, LOW);                          //set pin 1 to low
    digitalWrite(AIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

/********************************************************************************/
void leftMotor(int motorSpeed)                        //function for driving the left motor
{
  if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)
  {
    digitalWrite(BIN1, HIGH);                         //set pin 1 to high
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, HIGH);                         //set pin 2 to high
  }
  else                                                //if the motor should stop
  {
    digitalWrite(BIN1, LOW);                          //set pin 1 to low
    digitalWrite(BIN2, LOW);                          //set pin 2 to low
  }
  analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed
}

void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;
    while (mySerial.available() > 0 && newData == false){
      rc = mySerial.read();
      if (rc != endMarker) {
        receivedChars[ndx] = rc;
        ndx++;
        if (ndx >= numChars){
          ndx = numChars - 1;
        }
      }
      else {
        receivedChars[ndx] = '\0'; // terminate the string
        ndx = 0;
        newData = true;
      }
    }
}
/*****************************************************************************************/
void parseData() {      // split the data into its parts

    char * strtokIndx; // this is used by strtok() as an index
    strtokIndx = strtok(tempChars," ");      // get the first part - the string
    strcpy(botDir, strtokIndx); // copy it to messageFromPC
 
    strtokIndx = strtok(NULL, "\l\n"); // this continues where the previous call left off
    //strcpy(botSpeed, strtokIndx); // Use this line for sending speed as text
    botSpeed = atoi(strtokIndx);     // Use this line for sending speed as an integer

}
```

Now that we have added the Bluetooth element to our robot, we created a different block code as seen above. For this block code we added a list picker to control the Bluetooth. We also altered our code from the previous lab to use Bluetooth as well. We tried to run this code with the Bluetooth function in lab, but something wasn't working right, and we ran out of time before we could figure out how to fix it. 

# Discussion

Discussion Question: In a previous lab, we found out the minimum speed that will move the motors. What is the minimum speed that will move the complete car?

Now that we have attached the wheels and battery pack, we retested the minimum speed that will make our robot move. After plugging in values, we found that the lowest number input for speed in our code that made the car move was 70. This makes sense because in our previous lab, the minimum speed to get just the motors to move was 40, and now that we had added the wheels and the weight of the board and battery pack, it would make sense that it would take a higher number to see any movement. 

# Conclusion

The main takeaways from this lab are that we learned how to create an app using MIT App Inventor, create an interface and block code that allows the app to work with our Arduino and control our robot, and use the app inventor with Bluetooth to control our robot. At first, we were very confused about how the block code was supposed to control our robot, but now we see how it works with our Arduino IDE code and how each button or movement of the slider acts as the typed user inputs into the Arduino IDE code. 
