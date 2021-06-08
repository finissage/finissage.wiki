## Spring 常用注解

#### @ConfigurationProperties
@ConfigurationProperties 用于读取配置文件的配置到java类中 类似于 @Value
** 前提配置文件中的配置信息 **
```yml
demo:
    user:
        name: 张三
        age: 19
```

1. @ConfigurationProperties 和 @Component 结合的方式
```java
// 将类定义为一个bean的注解，比如 @Component,@Service,@Controller,@Repository
// 或者 @Configuration
@Component
// 表示使用配置文件中前缀为user1的属性的值初始化该bean定义产生的的bean实例的同名属性
// 在使用时这个定义产生的bean时，其属性name会是Tom
@ConfigurationProperties(prefix = "demo.user")
public class User {
	private String name;
    private Integer age;
	// 省略getter/setter方法
}
```

2. @ConfigurationProperties 和 @EnableConfigurationProperties 结合
```java
@ConfigurationProperties(prefix = "demo.user")
public class User {
	private String name;
    private Integer age;
	// 省略getter/setter方法
}
@SpringBootApplication
@EnableConfigurationProperties({User.class})
public class Application {
    public static void main(String[] args) throws Exception {
        SpringApplication.run(Application.class, args);
    }
}
```

3. @ConfigurationProperties 和 @Bean 结合使用
```java
@ConfigurationProperties(prefix = "demo.user")
public class User {
	private String name;
    private Integer age;
	// 省略getter/setter方法
}

@Configuration
public class DemoConfig() {
    @Bean
    public User getUser() {
        return new User();
    }
}
```