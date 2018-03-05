# Using Swagger with Rest API
## 1. Add Maven Dependencies to the pom.xml file: 

Swagger

`<dependency>`

    `<groupId>io.springfox</groupId>`
    `<artifactId>springfox-swagger2</artifactId>`
    `<version>2.7.0</version>`
`</dependency>`


Swagger-ui

`<dependency>`

    `<groupId>io.springfox</groupId>`
    `<artifactId>springfox-swagger-ui</artifactId>`
    `<version>2.7.0</version>`
`</dependency>`

## 2. Java configuration:

Create the SwaggerConfig class

`import org.springframework.context.annotation.Bean;`

`import org.springframework.context.annotation.Configuration;`

`import springfox.documentation.builders.PathSelectors;`

`import springfox.documentation.builders.RequestHandlerSelectors;`

`import springfox.documentation.spi.DocumentationType;`

`import springfox.documentation.spring.web.plugins.Docket;`

`import springfox.documentation.swagger2.annotations.EnableSwagger2;`


`@Configuration`

`@EnableSwagger2`

`public class SwaggerConfig {`

    `@Bean`

    `public Docket api() {`

        `return new Docket(DocumentationType.SWAGGER_2)`

                `.select()`

                `.apis(RequestHandlerSelectors.basePackage("com.example.demo")) //package with our controllers`

               `.paths(PathSelectors.regex("(?:/|/get/.*)")) //some endpoints cause errors, otherwise we would use .any()`

                `.build();`

    `}`

`}`

## 3. Verification:
Go the the 

`localhost:8080/swagger-ui.html`