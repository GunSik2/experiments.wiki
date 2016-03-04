- [spring boot properties](https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html)
- [reference guide](http://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
- boot main configuration
```
@EnableAutoConfiguration
@ComponentScan("com.opencredo.springboot")

@Configuration 
@EnableAutoConfiguration 
@ComponentScan

@SpringBootApplication
```
- boot property path
```
spring.config.location
```
- The default search path classpath:,classpath:/config,file:,file:config/ is always used, irrespective of the value of spring.config.location. 
- profile specific path
```
spring.profiles.active
```