How to compile project using Github Action and the online editor?  

The process is very similar to compiling HyperSerialESP32 but with some exceptions:
due to the hardware limitation of esp8266 board you can adjust only the serial port speed. 
You cannot change the default pinout or use other advanced HyperSerialESP32 features.  

1) Fork the project. You will commit all changes to your forked repository.

![obraz](https://user-images.githubusercontent.com/69086569/206233775-b0d267f2-c4ef-4f29-b3e1-aa1d96280f7f.png)

---

2) Enable your fork Github Action

![obraz](https://user-images.githubusercontent.com/69086569/206234166-959ab032-e356-478d-9ea6-8f9b217c8f4a.png)

---

3) Make your changes to `platformio.ini` file

![obraz](https://user-images.githubusercontent.com/69086569/205494692-043fda6d-7e43-41b4-94d7-ed2a785fdd68.png)

---

4) Turn on the online editor

![obraz](https://user-images.githubusercontent.com/69086569/206236097-0bbfbd3a-c4c4-4b30-9cac-b324c4901d8b.png)

---

5) Change default speed (`-DSERIALCOM_SPEED=`**2000000**) to desired speed.

---

6) Save changes (at the bottom of the page)

![obraz](https://user-images.githubusercontent.com/69086569/205495228-c1ca6647-16d4-4dea-a309-47a96b96a738.png)

---

7) After few minutes download your firmware

![obraz](https://user-images.githubusercontent.com/69086569/205495539-bbcd9219-8791-4759-9405-6ff4a99a9c26.png)

---

![obraz](https://user-images.githubusercontent.com/69086569/205495660-214ca594-e1a4-4cbf-89d0-a5784a04c94c.png)

