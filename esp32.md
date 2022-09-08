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
