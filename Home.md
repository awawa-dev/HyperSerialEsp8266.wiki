How to compile project using Github Action and change the speed or pinout for your board.
The process is very similar to compiling HyperSerialESP32 but with some exception:
due to the hardware limitation of esp8266 board you can adjust only the serial port speed. 
You cannot change the default pinout or use other advanced HyperSerialESP32 features.  

1) Fork the project. You will commit all changes to your forked repository.

![obraz](https://user-images.githubusercontent.com/69086569/205495715-2c8d1cfe-0895-462b-87df-b2df4e5eac88.png)

---

2) Enable your fork Github Action

![obraz](https://user-images.githubusercontent.com/69086569/205494536-a4b76c00-4475-4544-8365-b0b00d6fb8a0.png)

---

3) Make your changes to `platformio.ini` file

![obraz](https://user-images.githubusercontent.com/69086569/205494692-043fda6d-7e43-41b4-94d7-ed2a785fdd68.png)

---

4) Turn on the online editor

![obraz](https://user-images.githubusercontent.com/69086569/205494939-b65d830d-d98f-4439-b935-8a81732bfe0b.png)

---

5) Change default speed (`-DSERIALCOM_SPEED=`**2000000**) to desired speed.

---

6) Change pinout (`-DDATA_PIN=`**2** `-DCLOCK_PIN=`**0**) to desired pinout. `-DCLOCK_PIN` is used only for SPI leds, not for sk6812 or ws2812b.

---

7) Save changes (at the bottom of the page)

![obraz](https://user-images.githubusercontent.com/69086569/205495228-c1ca6647-16d4-4dea-a309-47a96b96a738.png)

---

8) After few minutes download your firmware

![obraz](https://user-images.githubusercontent.com/69086569/205495539-bbcd9219-8791-4759-9405-6ff4a99a9c26.png)

---

![obraz](https://user-images.githubusercontent.com/69086569/205495660-214ca594-e1a4-4cbf-89d0-a5784a04c94c.png)

