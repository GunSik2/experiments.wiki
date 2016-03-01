Spring boot cli
- [manual installation](https://docs.spring.io/spring-boot/docs/current/reference/html/getting-started-installing-spring-boot.html#getting-started-installing-the-cli)
- [cli guide](https://docs.spring.io/spring-boot/docs/current/reference/html/cli-using-the-cli.html)

Spring boot groovy sample
- hello.groovy
``` groovy
@RestController
class GreetingsRestController {

  @RequestMapping("/hi/{name}")
  def hi(@PathVariable String name) {
    [ greeting : "Hello, " + name + "!" ]
  }
}
```
- run
``` bash
spring run hello.groovy
```

Spring MVC 
- [SPRING INITIALIZR](http://start.spring.io/)
  - check  
