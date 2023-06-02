# Introduction

Resilience4j is a lightweight, fault-tolerance library designed for Java applications. It provides several resilience patterns and features to help developers build resilient and robust applications. Resilience4j is inspired by the Netflix Hystrix library and designed to be more lightweight and modular. Resilience4j provides higher-order functions (decorators) to enhance any functional interface, lambda expression or method reference with a Circuit Breaker, Rate Limiter, Retry or Bulkhead. You can stack more than one decorator on any functional interface, lambda expression or method reference. The advantage is that you can select the decorators you need and nothing else.

**Note:** Resilience4j 2 requires Java 17

# Maven Dependency
## For Manual 
```yaml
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
```yaml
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
