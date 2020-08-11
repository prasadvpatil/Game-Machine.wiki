# SUB-SYSTEM 1:

**Sub-system name:**
  MOVEMENT
![pro](https://user-images.githubusercontent.com/47154069/56786911-42c19f00-6818-11e9-8f16-81c779b1ed20.png)





**Fabrication plan**
The sprint 1 has the fuction of controlling the bot by using andriod app and bluetooth with the help of the code 

**Interaction aspect details**
The movement of the bot was designed according to the picture in CAD. Bluetooth controlled bot is controlled by using an android mobile phone. Here android phone is used as a transmitting device and Bluetooth module placed in the bot is used as a receiver. Android phone will transmit command using its inbuilt Bluetooth to the bot so that it can move in the required direction like moving forward, reverse, left, right and stop. This bot has 2 DC motors at its rear side. The rear side motor is used for driving the car in the forward and backward direction. A Bluetooth module is used to receive the command from android phone and Arduino mega is used for controlling the whole system. A motor driver is connected to Arduino to run the bot.Motor drivers input pins are connected to arduinos digital pin number respectively. Here we have used 2 DC motors to drive the bot in which one motor is connected in output pin of motor driver and another motor is connected.  A 6 volt Battery is also used to power the motor driver for driving motors. Bluetooth module’s RX and tx pins are directly connected at tx and Rx of Arduino. And VCC and ground pin of Bluetooth module is connected at +5 volt and gnd of Arduino. And a 9-volt battery is used for power the circuit at Arduino’s Vin pin. The laser is used in order to shoot the target.







**Program**


  const int pinLaser = 11;
void setup() {
  // put your setup code here, to run once:
 
  pinMode(7,OUTPUT);
  pinMode(8,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(6,OUTPUT);
  pinMode(5,OUTPUT);

  pinMode(pinLaser, OUTPUT); // set the laser pin to output mode
  
   
  Serial.begin(9600);
  
}

void loop()
{
  // put your main code here, to run repeatedly:
  char data;
 data=Serial.read();
 
 if(data=='1')  //fwd
 {
    digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(9,HIGH);
    digitalWrite(10,LOW);
 }


  if(data=='2')  //back
 {
    digitalWrite(7,HIGH);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,HIGH);
 }


  if(data=='3')  //left
 {
    digitalWrite(7,LOW);
    digitalWrite(8,HIGH);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
 }



  if(data=='4')  //right
 {
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,HIGH);
    digitalWrite(10,LOW);
 }


  if(data=='5')  //stop
 {
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    digitalWrite(6,LOW);
    digitalWrite(5,LOW);
 }


 if(data=='6')  //shoot laser 
 {
  digitalWrite(pinLaser, HIGH);

  delay(3000);
  digitalWrite(pinLaser,LOW);
 
  }  

  
  if(data=='7')  //laser up
 {
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    
 }

   
  if(data=='8')  //laser down
 {
    digitalWrite(6,LOW);
    digitalWrite(5,HIGH);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(9,LOW);
    digitalWrite(10,LOW);
    
 }
 
}


**Sub-system image**
![IMG-20190419-WA0009](https://user-images.githubusercontent.com/47154069/56787500-51a95100-681a-11e9-858f-b69cd17e5c0f.jpg)


**App Image**

![ ](https://i.postimg.cc/MpXVJs7m/Screenshot-2019-05-08-10-47-29-060-appinventor-ai-prajwal26g-ss1.png)

