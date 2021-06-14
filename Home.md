Welcome to the SpringBoot-Example-Project wiki!

Before running install java and maven

Windows:

[Get JDK-11](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)

[Get Maven](http://maven.apache.org/install.html)

Linux:

For apt packet manager:
```bash
root@pc:~# apt-get install mvn default-jre
```
For pacman packet manager:
```bash
root@pc:~# pacman -S maven jre11-openjdk 
```
 Clone repository and make maven clean install after changing direcory.
I don't implemented tests so if you run with tests it will fail.

```bash
user@pc:~$ git clone https://github.com/PxChainWarden/SpringBoot-Example-Project.git
user@pc:~$ cd SpringBoot-Example-Project/FilmsApp/
user@pc:~/SpringBoot-Example-Project/FilmsApp/$ mvn clean install -DskipTests
```
 After maven finished building we can start our application. It runs on http://localhost:8081/
```bash
user@pc:~/SpringBoot-Example-Project/FilmsApp/$ cd target/
user@pc:~/SpringBoot-Example-Project/FilmsApp/target/$ java -jar FilmsApp-0.0.1-SNAPSHOT.jar
```

App got 2 main pages;
 
 localhost:8081/

 localhost:8081/admin

 Inside localhost:8081/admin we can choose beetwen movies and actors which redirects us to a page you can create/edit/delete movies and actors.
 
 Inside localhost:8081/ we can see list of movies. If we click on a movie it redirects us to movie details page.

 Both pages can filter results by movie name, movie type, actor and sort by release date.

 Url is not required, multiple actors can selected, actors can searched by typing and can removed by pressing backspace when adding/editing movie.

 Database is empty when freshly installed. I would suggest add some actors then add some movies to test how app works.