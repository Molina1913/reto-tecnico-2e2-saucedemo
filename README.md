# 🔍 Reto técnico Saucedemo 2E2

Este proyecto implementa pruebas automatizadas utilizando Serenity BDD, aplicando el patrón de diseño Screenplay, junto con Java 17, Cucumber y Gradle. Incluye automatización de pruebas para interfaz de usuario (UI).

## 🛠️ Tecnologías y herramientas

- [Java 17](https://www.oracle.com/java/)
- [Serenity BDD](https://serenity-bdd.github.io/theserenitybook/)
- [Gradle](https://gradle.org/)
- JUnit
- Cucumber
- IntelliJ
- Git & GitHub

## 🚀 Cómo ejecutar las pruebas

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Molina1913/reto-tecnico-2e2-saucedemo.git

2. Asegúrate de tener Java 17 instalado y JAVA_HOME configurado.

3. Ejecuta las pruebas:
   ```bash
   ./gradlew clean test aggregate

4. Abre el reporte en tu navegador:
    ```bash
    target/site/serenity/index.html

## 📁 Estructura del proyecto

    ```├── src
       │ ├── main
       │ │ │ └── ... (interactions, questions, tasks, util, ui)
       │ ├── test
       │ │ ├── java
       │ │ │ └── ... (tests, steps, features)
       ├── build.gradle
       └──README.md


## ✅ Funcionalidades automatizadas
UI Web (Saucedemo)
- Login
- Selección de productos
- Visualización de carrito de compras
- Realización del checkout
