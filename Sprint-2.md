**Sub-System name**
       SENSOR
 

![prooo](https://user-images.githubusercontent.com/47154069/56788013-e5c7e800-681b-11e9-8108-3d23a5a7e9e9.jpg)





**Fabrication process**
This sprint is been devolpoed by using display pannel,arduino UNO and photodiode.The main function of this sprint is to count the score and display it






**interaction aspect details**
The sprint 2 is also designed on the picture developed from CAD. In this sub_system we use Arduino UNO, photodiodes and display panel for displaying the score which is been scored by the user when playing the game. When the photodiode detects laser rays from the laser which is been produced by the bot at the target, the current goes to the ground through the photodiode where the current to the analog pin of Arduino is high so that, we will get high values from the digital pin of Arduino and the buzzer get activated. In case when no laser rays fall on the photodiode the photodiode doesn't conduct any current so, the current from the digital pin and goes to analog pin through the resister so, the readings from the analog pin of Arduino will below low and the buzzer does not activate.By the use of code arduino  detects the change and counts the score





**program**
#include<Wire.h>        
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);
unsigned long myDesiredTime;
unsigned long startTime,stopTime;
int count=0;
bool ldr;



void setup()
{
  // initialize the LCD
  lcd.begin();
  
  lcd.backlight();
  lcd.clear();
  lcd.print("Time Bound ");
   lcd.setCursor (0,1); // go to start of 2nd line
    lcd.print("3 minutes");
  
  pinMode(3,INPUT); //ldr pin
  Serial.begin(9600);

  myDesiredTime=3*60*1000;

  startTime=0;
  
  stopTime=0;
 
}

void loop()
{
   ldr=digitalRead(3);
   Serial.print(ldr);
  if(stopTime-startTime<=myDesiredTime)
  {if(ldr==LOW)
  {
    stopTime=millis();
    count++;
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("LASER STRIKE!!!!!");
    Serial.println(ldr);
    lcd.setCursor (0,1); // go to start of 2nd line
    lcd.print("Score :");
    lcd.print(count);
    delay(1000);
   
  }
  }

  else
  {
    lcd.clear();
    lcd.setCursor(0,0);
    lcd.print("LASER STRIKE!!!!!");
    lcd.setCursor (0,1); // go to start of 2nd line
    lcd.print("Time Over!!!!!");
  }
  
  delay(1000);
  /*else
  {
    lcd.print("LASER STRIKE!!!!!!");
    lcd.setCursor (0,1); // go to start of 2nd line
    lcd.print(count);
    delay(5000);
  }
  */
}





**Sub-System image**
 
![IMG-20190419-WA0013](https://user-images.githubusercontent.com/47154069/56980259-82caae00-6b99-11e9-8567-b86c2c5a7ce4.jpg)



![IMG-20190502-WA0033](https://user-images.githubusercontent.com/47154069/57315233-c92b8a00-7110-11e9-89f9-4035c4be4f0c.jpg)
