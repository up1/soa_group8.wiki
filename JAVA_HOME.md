## Solution 1: Setup Temporary JAVA Environment Variables

**1. ค้นหาที่อยู่ของ Java -> jdk**

![1](https://raw.githubusercontent.com/up1/soa_group8/master/1.png)

**2. เปิด Command Prompt พิมพ์คำสั่ง**
* `set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_71`
* `set PATH=.;%JAVA_HOME%\bin;%PATH%`

โดยสามารถตรวจสอบได้ว่าการติดตั้งสำเร็จหรือไม่โดยพิมพ์คำสั่ง `javac -version` ถ้าสำเร็จจะแสดง version ของ java compiler


![2](https://lh4.googleusercontent.com/bkwPdg7DC5n0Mstzjn8vMZEOfZDUK94OSRXNfIQBDKEYV8AnS_idXOwU37Gep1dsC8b9QjC_-YvK8vg=w1366-h638)