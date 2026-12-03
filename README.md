README.md
MD
now
# First Project Java Spring
 
A simple Spring Boot web application created for the Vistula University course. It shows a basic REST-style endpoint and a Thymeleaf page rendered on the server.
 
## Technologies
 
- Java 17
- Spring Boot 3.0.13
- Spring Web
- Thymeleaf
- Maven (wrapper included)
 
## Features
 
- `GET /` returns a plain text greeting.
- `GET /greeting?name=Vistula` renders a Thymeleaf page with a personalized greeting and an image. If `name` is missing, it defaults to `World`.
 
## Project structure
 
```
src/main/java/pl/edu/vistula/firstprojectjavaspring/
├── FirstProjectJavaSpringApplication.java   # application entry point
└── controller/HelloController.java          # web endpoints
src/main/resources/
├── templates/greeting.html                  # Thymeleaf template
├── static/images/vistula.png                # static image
└── application.properties
src/test/java/.../FirstProjectJavaSpringApplicationTests.java
```
 
## Requirements
 
- JDK 17 or newer
- No separate Maven installation needed (use `mvnw`)
 
## Run the application
 
```bash
./mvnw spring-boot:run        # Linux / macOS
mvnw.cmd spring-boot:run      # Windows
```
 
The app starts on <http://localhost:8080>.
 
## Try it
 
- <http://localhost:8080/>
- <http://localhost:8080/greeting>
- <http://localhost:8080/greeting?name=Vistula>
 
## Run the tests
 
```bash
./mvnw test
```
 
## Author
 
Necmettin Kızıldağ
 
