# MySSM

A custom implementation of a Spring-like framework focusing on Inversion of Control (IoC), Dependency Injection (DI), and a basic Model-View-Controller (MVC) architecture. This project serves as a educational reproduction of the core mechanisms used in the Spring Framework.

## Features

- **Custom IoC Container**: A `BeanFactory` implementation that manages bean lifecycles and dependencies.
- **Dependency Injection**: Supports both Setter injection and Constructor injection via XML configuration.
- **Custom Annotations**: Implementation of custom stereotypes and mapping annotations:
    - `@MyController`, `@MyService`, `@MyRepository` for component scanning.
    - `@MyAutowired` for automatic dependency injection.
    - `@MyRequestMapping` and `@MyModelAttribute` for web request handling.
- **Basic MVC Pattern**: Includes a request mapping system, controllers, and a custom `ModelAndView` implementation.
- **XML Configuration**: Support for defining bean definitions and dependencies through external XML files.

## Technology Stack

- **Language**: Java 8
- **Build Tool**: Maven
- **Libraries**:
    - `dom4j`: For XML parsing and configuration loading.
    - `Lombok`: To reduce boilerplate code.
    - `SLF4J`: For logging.
    - `MySQL Connector/Java`: For database connectivity.
    - `Servlet API / JSP API`: For web container integration.

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 1.8
- Apache Maven
- A Servlet Container (e.g., Apache Tomcat)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/836219171/MySSM.git
   ```

2. Navigate to the project directory:
   ```bash
   cd start
   ```

3. Build the project using Maven:
   ```bash
   mvn clean install
   ```

### Usage

#### 1. Running the IoC Container
You can test the custom `ApplicationContext` by running the `main` method in `spring.factory.ApplicationContext`. This will load the `application.xml` configuration and instantiate beans based on the defined rules.

#### 2. Deploying the Web Application
The project is packaged as a `.war` file.
1. Build the WAR file: `mvn package`
2. Deploy the resulting `start.war` (found in the `target` folder) to your local Tomcat server.
3. Access the controllers via the configured mappings (e.g., `/hello` or `/register`).

## Project Structure

- `spring.annotation`: Custom annotations for the framework.
- `spring.factory`: Core IoC logic, including `ApplicationContext` and `BeanFactory`.
- `spring.xml`: XML parsing and configuration loading logic.
- `spring.springmvc`: Core MVC implementation.
- `spring.demo`: Example implementation of the Controller-Service-Repository pattern.
