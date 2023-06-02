# Introduction

Resilience4j is a lightweight, fault-tolerance library designed for Java applications. It provides several resilience patterns and features to help developers build resilient and robust applications. Resilience4j is inspired by the Netflix Hystrix library and designed to be more lightweight and modular. Resilience4j provides higher-order functions (decorators) to enhance any functional interface, lambda expression or method reference with a Circuit Breaker, Rate Limiter, Retry or Bulkhead. You can stack more than one decorator on any functional interface, lambda expression or method reference. The advantage is that you can select the decorators you need and nothing else.

**Note:** Resilience4j 2 requires Java 17

# Maven Dependency
## For Manual 
```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-circuitbreaker</artifactId>
    <version>${resilience4jVersion}</version>
</dependency>
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-ratelimiter</artifactId>
    <version>${resilience4jVersion}</version>
</dependency>
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-retry</artifactId>
    <version>${resilience4jVersion}</version>
</dependency>
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-bulkhead</artifactId>
    <version>${resilience4jVersion}</version>
</dependency>
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-cache</artifactId>
    <version>${resilience4jVersion}</version>
</dependency>
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-timelimiter</artifactId>
    <version>${resilience4jVersion}</version>
</dependency>
```

## For Spring Boot
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

# CircuitBreaker
## Introduction
The circuit breaker is a resilience pattern and feature that helps improve the stability and fault tolerance of your application when interacting with remote services or dependencies.

The circuit breaker pattern is inspired by the electrical circuit breaker, which is designed to protect an electrical circuit from damage caused by an excessive current. Similarly, the circuit breaker pattern in Resilience4j protects your application from failures and reduces the impact of a failing service or dependency.

The CircuitBreaker is implemented via a finite state machine with three normal states: `CLOSED`, `OPEN` and `HALF_OPEN` and two special states `DISABLED` and `FORCED_OPEN`.

![alt text](https://files.readme.io/39cdd54-state_machine.jpg)

**Closed:** In the closed state, the circuit breaker allows requests to pass through to the remote service as usual. It assumes that the remote service is functioning properly.

**Open:** If the number of failures or errors crosses a predefined threshold, the circuit breaker transitions to the open state. In this state, the circuit breaker immediately stops allowing requests to pass through. Instead, it short-circuits the calls and returns an error or fallback response directly to the caller. This helps prevent further requests from overwhelming the failing service and allows it some time to recover.

**Half-Open:** After a certain time duration, the circuit breaker enters the half-open state. In this state, it allows a limited number of requests to pass through to the remote service to check if it has recovered. If these requests are successful, the circuit breaker transitions back to the closed state. Otherwise, if any of the requests fail, it returns to the open state.

The CircuitBreaker uses a sliding window to store and aggregate the outcome of calls. You can choose between a `count-based sliding window` and a `time-based sliding window`. The count-based sliding window aggregrates the outcome of the last N calls. The time-based sliding window aggregrates the outcome of the calls of the last N seconds.

### Count-based sliding window
The count-based sliding window is implemented with a circular array of N measurements. If the count window size is 10, the circular array has always 10 measurements. The sliding window incrementally updates a total aggregation. The total aggregation is updated when a new call outcome is recorded. When the oldest measurement is evicted(remove), the measurement is subtracted from the total aggregation and the bucket is reset. (Subtract-on-Evict)

### Time-based sliding window
The time-based sliding window is implemented with a circular array of N partial aggregations (buckets).
If the time window size is 10 seconds, the circular array has always 10 partial aggregations (buckets). Every bucket aggregates the outcome of all calls which happen in a certain epoch second. (Partial aggregation). The head bucket of the circular array stores the call outcomes of the current epoch second. The other partial aggregations store the call outcomes of the previous seconds.
The sliding window does not store call outcomes (tuples) individually, but incrementally updates partial aggregations (bucket) and a total aggregation.
The total aggregation is updated incrementally when a new call outcome is recorded. When the oldest bucket is evicted, the partial total aggregation of that bucket is subtracted from the total aggregation and the bucket is reset. (Subtract-on-Evict)


## Failure rate and slow call rate thresholds
The state of the CircuitBreaker changes from CLOSED to OPEN when the failure rate is equal or greater than a configurable threshold. For example when more than 50% of the recorded calls have failed. By default, all exceptions count as a failure. You can define a list of exceptions which should count as a failure. All other exceptions are then counted as a success unless they are ignored.

The failure rate and slow call rate can only be calculated if a minimum number of calls were recorded. For example, if the minimum number of required calls is 10, then at least 10 calls must be recorded before the failure rate can be calculated. If only 9 calls have been evaluated the CircuitBreaker will not trip open even if all 9 calls have failed.

The CircuitBreaker rejects calls with a `CallNotPermittedException `when it is OPEN. After a wait time duration has elapsed, the CircuitBreaker state changes from OPEN to HALF_OPEN and permits a configurable number of calls to see if the backend is still unavailable or has become available again. Further calls are rejected with a `CallNotPermittedException`, until all permitted calls have been completed. If the failure rate or slow call rate is then equal or greater than the configured threshold, the state changes back to OPEN.

## Create a CircuitBreakerRegistry

Resilience4j comes with an in-memory CircuitBreakerRegistry based on a ConcurrentHashMap which provides thread safety and atomicity guarantees. You can use the CircuitBreakerRegistry to manage (create and retrieve) CircuitBreaker instances. You can create a CircuitBreakerRegistry with a global default CircuitBreakerConfig for all of your CircuitBreaker instances as follows.

```java
CircuitBreakerRegistry circuitBreakerRegistry = 
  CircuitBreakerRegistry.ofDefaults();
```

[See how to configure CircuitBreaker with Java](https://resilience4j.readme.io/docs/circuitbreaker#:~:text=.ofDefaults()%3B-,Create%20and%20configure%20a%20CircuitBreaker,-You%20can%20provide)

**Configure CircuitBreaker from the application.yml file**
```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventory:
        registerHealthIndicator: true
        event-consumer-buffer-size: 10
        slidingWindowType: count_based
        slidingWindowSize: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 5s
        permittedNumberOfCallsInHalfOpenState: 10
        automaticTransitionFromOpenToHalfOpenEnabled: true
```

# Bulkhead
Bulkhead pattern is a resilience pattern and feature that helps isolate different parts of your application from each other, preventing failures in one part from affecting the overall system. It provides a way to limit the concurrency and resource allocation for specific operations or components.

The Bulkhead pattern is inspired by the bulkheads found in ships, which are compartments that help contain water in case of a breach, preventing the entire ship from sinking. Similarly, in software systems, the Bulkhead pattern provides a level of isolation and containment to limit the impact of failures.

Here's how the Bulkhead pattern works in Resilience4j:

**Controlling Concurrency:** The Bulkhead pattern allows you to control the maximum number of concurrent executions of a specific operation or a group of related operations. By limiting the concurrency, you can prevent one operation from overwhelming system resources and affecting the availability and performance of other operations.

**Resource Allocation:** The Bulkhead pattern helps allocate resources in a controlled manner. Each bulkhead represents a pool of resources, such as threads or connections, that are dedicated to a specific operation or a set of operations. By limiting the number of resources available to each bulkhead, you can prevent resource exhaustion and ensure fair resource utilization across different components of your application.

**Isolation:** With Bulkhead, failures in one part of your application are contained and do not propagate to other parts. For example, if one bulkhead experiences a failure or high latency, it does not impact the availability or performance of other bulkheads.

Resilience4j allows you to define and configure bulkheads for specific operations or components in your application. You can control the maximum concurrency, thread pool size, and resource limits for each bulkhead. This way, you can allocate resources based on the importance and characteristics of different operations.

By using the Bulkhead pattern, you can achieve better fault tolerance and performance isolation in your application. It helps prevent failures from cascading across different components and ensures that critical operations or components are not negatively impacted by the behaviour of others.


# RateLimiter
Rate limiting is a technique to prepare your API for scale and establish high availability and reliability of tour service. **It helps to detect limits surplus or limit specific type requests.** You can simply decline this over-limit request, build a queue to execute them later or combine these two approaches in some way.
