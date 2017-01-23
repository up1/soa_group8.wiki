## Installing Apache Maven

**1. เปิด https://maven.apache.org/download.cgi เพื่อดาวน์โหลด `Binary zip archive: apache-maven-3.3.9-bin.zip`**

![3](https://lh6.googleusercontent.com/4-GcASSNvO2OCHrvhv-MBN3iPOmIeF2aliEL4DYWw-ZUV30Q_f8EWESKZSyLTL-yHoUdnFtrM4DJ9ZM=w1366-h662)

**2. แตกไฟล์ `apache-maven-3.3.9-bin.zip`**

![4](https://lh4.googleusercontent.com/GebIkh3GBJQ-FxstKyz5h5Aulpm4E7fZ3u5c63ku3umzHTOzBkVc1YUqHTQMocGs9TaU9g3I_G2RrDA=w1366-h662)

**3. เปิด Command Prompt และพิมพ์คำสั่งที่โยงไปยังที่เก็บไฟล์ที่ดาวน์โหลด**
* `set MAVEN_HOME=D:\Download Programs\Apache Maven\apache-maven-3.3.9`
* `set PATH=.;%MAVEN_HOME%\bin;%PATH%`

โดยสามารถตรวจสอบได้ว่าการติดตั้งสำเร็จหรือไม่โดยพิมพ์คำสั่ง `mvn -version` ถ้าสำเร็จจะแสดง version ของ Apache Maven

![5](https://lh5.googleusercontent.com/wMIvy7hELa5Sd3wHnrXNRD1yQR1RYdKi3qHtCW8I0YLpHDTSIyOiowi_FF2zRrWSmgyIA7CUDcfiliQ=w1366-h662)
