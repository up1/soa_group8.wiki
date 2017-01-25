## Using Maven to build project

**1. ดาวน์โหลดไฟล์ `demo-service` จาก https://github.com/up1/demo-service**

**2. แตกไฟล์ `demo-service-master`**

![6](https://raw.githubusercontent.com/up1/soa_group8/master/Assignment_1/Images/6.png)

**3. เปิด Command Prompt โดยย้ายไดเร็กทอรี่ `cd` ไปที่โฟล์เดอร์ `user-service` ที่ได้ดาวน์โหลดมา**

**4. ทำการ Build Project โดยใช้คำสั่ง `mvn clean package`**
![7](https://raw.githubusercontent.com/up1/soa_group8/master/Assignment_1/Images/7.png)

**5. ทำการ Run `user-service.jar` โดยใช้คำสั่ง `java -jar ./target/user-service.jar`**
![8](https://raw.githubusercontent.com/up1/soa_group8/master/Assignment_1/Images/8.png)

**6. TomcatEmbeddedServletContainer: Tomcat started on port 9001**
![9](https://raw.githubusercontent.com/up1/soa_group8/master/Assignment_1/Images/9.png)

**7. ลองเปิด Browser โดยเข้า URL (localhost:9001/user)**
![10](https://raw.githubusercontent.com/up1/soa_group8/master/Assignment_1/Images/10.png)

