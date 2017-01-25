1. Firstly, You have to clone our repository.
2. Change the current directory to "/soa_group8/Assignment_2"
3. Type this command into your command line console.
`` $mvn clean package && java -jar ./target/user-service.jar ``
4. Then, Go to URL **http://localhost:9001/users** and try to add some parameters or something like this **http://localhost:9001/users?page=1&item_per_page=10** (Default value of parameters 'page' and 'item_per_page' are 1 and 10 by order).

**Ps.** Don't be worry about example data because we have prepared example data already.
**Ps2.** At first, You have to create mysql database named "demo" and set the root password to '123456'.