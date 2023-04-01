# Mono

## 1. Mono example
```java
package net.javaguides.springbootwebfluxdemo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import reactor.core.Disposable;
import reactor.core.publisher.Mono;

class SpringbootWebfluxDemoApplicationTests {

	@Test
	void contextLoads() {

		// publisher
		Mono<?> mono = Mono.just("java guides")
				.log();
		mono.subscribe((e) -> {
			System.out.println(e);
		});
	}

}

```

## 2. onError() 
```java
package net.javaguides.springbootwebfluxdemo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import reactor.core.Disposable;
import reactor.core.publisher.Mono;

class SpringbootWebfluxDemoApplicationTests {

	@Test
	void contextLoads() {

		// publisher
		Mono<?> mono = Mono.just("java guides")
				.then(Mono.error(new RuntimeException("Exception while emitting the data")))
				.log();
		mono.subscribe((e) -> {
			System.out.println(e);
		}, throwable -> System.out.println(throwable.getMessage()));
	}

}
```

# Flux
## 1. Flux example
```
	@Test
	public void testFlux(){
		Flux<String> stringFlux = Flux.just("orange", "banana", "mango", "apple")
				.log();

		stringFlux.subscribe((element) -> {
			System.out.println(element);
		});
	}
```

## 2. concatWithValues("watermelon")
```java
	@Test
	public void testFlux(){
		Flux<String> stringFlux = Flux.just("orange", "banana", "mango", "apple")
				.concatWithValues("watermelon")
				.log();

		stringFlux.subscribe((element) -> {
			System.out.println(element);
		});
	}
```
## 3. onError()
```java
	@Test
	public void testFlux(){
		Flux<String> stringFlux = Flux.just("orange", "banana", "mango", "apple")
				.concatWithValues("watermelon")
				.concatWith(Flux.error(new RuntimeException("Exception while emitting data")))
				.log();

		stringFlux.subscribe((element) -> {
			System.out.println(element);
		}, throwable -> System.out.println(throwable.getMessage()));
	}
```