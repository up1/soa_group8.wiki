# Monitoring with Spring Boot Actuator and Prometheus
## Spring Boot Actuator
1. เพิ่ม dependency ใน pom.xml สำหรับแต่ละ Service
   ```
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-actuator</artifactId>
   </dependency>
   ```
2. จะมี 4 endpoint ใหม่ที่สามารใช้งานได้
   * /health
   * /trace
   * /info
   * /metrics 
3. เพิ่ม properties ด้านล่างลงไปใน application.properties เพื่อให้ /info แสดง
   ```
   info.app.name=Demo Service
   info.app.description=Demo Description
   info.app.version=1.0.0
   ```
## Prometheus
1. Download [Prometheus](https://prometheus.io/download/)
2. เพิ่ม dependency ไปยัง pom.xml สำหรับแต่ละ Service จะได้ endpoint ใหม่คือ /prometheus
   ```
   <dependency>
       <groupId>com.moelholm</groupId>
       <artifactId>prometheus-spring-boot-starter</artifactId>
       <version>1.0.1</version>
   </dependency>
   ```
3. extract file Prometheus
4. แก้ไขไฟล์ prometheus.yml โดยเพิ่ม job ใหม่ตรงส่วนของ scrape_configs ตาม format ดังนี้
   ```
   - job_name: 'demo-service'
     scrape_interval: 5s
     metrics_path: '/prometheus'
     static_configs:
       - targets: ['localhost:9000']
   ```
5. run prometheus.exe แล้วไปที่ [link](http://localhost:9090)
6. เมื่อเข้าไปยัง /target จะเห็น status ของ service แต่ละตัวขึ้นมา