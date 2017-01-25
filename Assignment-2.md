# Assignment 2

1. Firstly, You have to clone our repository, then you will be got 1 directory named "assignment_2".
2. Change current directory to "assignment_2".
3. Type these commands into command line console.

```
$mvn clean package
$java -jar ./target/user-service.jar
```

4. And go to URL **http://localhost:9001/users** and try to add some parameters something like this **http://localhost:9001/users?page=1&item_per_page=10** (Default value of parameters 'page' and 'item_per_page' are 1 and 10 by order)
