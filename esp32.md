# ADC
<img width="1329" alt="Screenshot 2022-09-06 at 08 32 41" src="https://user-images.githubusercontent.com/103558923/188524015-a026f835-6c0d-4791-8203-41473c6177e3.png">

代碼：
https://github.com/ChongsioU/Logbook/blob/main/week%2002/ADC

    void setup() {
      // put your setup code here, to run once:
      Serial.begin(115200);
    }
    
    void loop() {
      // put your main code here, to run repeatedly:
      Serial.println(analogRead(A0));
      delay(100);
    } 

# I2C
代碼：https://github.com/ChongsioU/Logbook/blob/main/week%2002/I2c

## Say My Name

lid:
https://github.com/adafruit/Adafruit_SSD1306

代碼：
    
    /*********
    Rui Santos
    Complete project details at https://randomnerdtutorials.com  
    *********/

    #include <Wire.h>
    #include <Adafruit_GFX.h>
    #include <Adafruit_SSD1306.h>
    
    #define SCREEN_WIDTH 128 // OLED display width, in pixels
    #define SCREEN_HEIGHT 64 // OLED display height, in pixels

    // Declaration for an SSD1306 display connected to I2C (SDA, SCL pins)
    Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

    void setup() {
      Serial.begin(115200);

      if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) { // Address 0x3D for 128x64
        Serial.println(F("SSD1306 allocation failed"));
        for(;;);
      }
      delay(2000);
      display.clearDisplay();

      display.setTextSize(1);
      display.setTextColor(WHITE);
      display.setCursor(0, 10);
      // Display static text
      display.println("Chong Sio U");
      display.display(); 
    }

    void loop() {
  
    }
# 霍尔傳感器
霍爾傳感器首先是實用於測量磁場，此外還可測量產生和影響磁場的物理量
用途：位置測量、轉速測量、電流測量

代碼：

    void setup() {
      // put your setup code here, to run once:
      Serial.begin(115200);
    }
    void loop() {
      // put your main code here, to run repeatedly:
      Serial.println(hallRead());
      delay(100);
    }



# 觸摸傳感器

    void setup()
    {
      Serial.begin(115200);
      delay(1000); // give me time to bring up serial monitor
      Serial.println("FireBeetle Board-ESP32 Touch Test");
    }
    void loop(){
    Serial.println(touchRead(T2)); // get value using T0->D9 delay(1000);
    }


# Deep_Sleep

    void setup() {
      // put your setup code here, to run once:
      pinMode(D9,OUTPUT);
      digitalWrite(D9,HIGH);
      delay(1000);
      digitalWrite(D9,LOW);
      ESP.deepSleep(5000000);
    }
    void loop() {
      // put your main code here, to run repeatedly:
    }