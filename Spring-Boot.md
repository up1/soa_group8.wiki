## Using Maven to build project

**1. ดาวน์โหลดไฟล์ `demo-service` จาก https://github.com/up1/demo-service**

**2. แตกไฟล์ `demo-service-master`**

![6](https://lh3.googleusercontent.com/_pHdmlpwRv16HJ2XNp3BuxmQtCJKEzQJNP2ip99f56wrC5PpRTyaZI4ZdCbYDNn58eE8zZ5SqD07UfM=w1366-h638)

**3. เปิด Command Prompt โดยย้ายไดเร็กทอรี่ `cd` ไปที่โฟล์เดอร์ `user-service` ที่ได้ดาวน์โหลดมา**

**4. ทำการ Build Project โดยใช้คำสั่ง `mvn clean package`**
![7](https://lh6.googleusercontent.com/6hyOs0WYYsYCDISzKkJfhrZNCW1CXtr7zi7JaRxIKXb_XdbNpdryxxxjibANYiLpd5-7L2LoX-mli60=w1366-h638)

**5. ทำการ Run `user-service.jar` โดยใช้คำสั่ง `java -jar ./target/user-service.jar`**
![8](https://lh4.googleusercontent.com/Vo7J44r2lkggGAh0VNf-ZNCHc9fn77PxZG-JNIZleNFHfCBSxY6tdxK6W9IitFI2msAzhhN-oAWieRE=w1366-h638)

**6. TomcatEmbeddedServletContainer: Tomcat started on port 9001**
![9](https://lh6.googleusercontent.com/fzuAUP1ElChQVoD0iKXmgLjcOHqGUfoGfNF75imtEFPGPQU9HtdmVo7TP2nkXu7BCKU8Dqf9BCNZ50Y=w1366-h638)

**7. ลองเปิด Browser โดยเข้า URL (localhost:9001/user)**
![10](https://lh3.googleusercontent.com/D5O1sSNT7UaDtvnk7MbGQ0fV_e00aqxt3jQ96L_LlUo9tzeVDFuxBcZOb6vnfeezFeg78HWp1yrwmRM=w1366-h638)

