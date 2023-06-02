# Introduction

Resilience4j is a lightweight, fault-tolerance library designed for Java applications. It provides several resilience patterns and features to help developers build resilient and robust applications. Resilience4j is inspired by the Netflix Hystrix library and designed to be more lightweight and modular. Resilience4j provides higher-order functions (decorators) to enhance any functional interface, lambda expression or method reference with a Circuit Breaker, Rate Limiter, Retry or Bulkhead. You can stack more than one decorator on any functional interface, lambda expression or method reference. The advantage is that you can select the decorators you need and nothing else.

**Note:** Resilience4j 2 requires Java 17