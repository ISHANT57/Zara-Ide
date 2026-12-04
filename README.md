# Zara-Ide

First version of a web IDE for ZARA, a small scripting language, served by a Spring Boot backend.

> **Superseded.** This is the earlier version (April 2026). Development continued in [Zara-Interpreter-IDE](https://github.com/ISHANT57/Zara-Interpreter-IDE), which has a React + TypeScript front end, a more capable interpreter (indented blocks, `otherwise`, `loop while`, comments) and a [live demo](https://zara-interpreter-ide-zbaf.onrender.com). Use that repo for anything new.

## What it is

This repo contains the ZARA interpreter built as a team project for the Advanced OOP in Java course at Sitare University (the standalone engine is in [ZARA-Interpreter-Engine](https://github.com/ISHANT57/ZARA-Interpreter-Engine)), plus a Spring Boot app that runs it in the browser. The page is a single HTML/JavaScript file with an editor, example programs, save-to-file and share-link buttons, and Output, Variables and AST tabs; code is executed through `POST /api/execute`, and the Variables and AST tabs are worked out in the browser. The language is the engine's early form: `set`, `show`, `when <cond>:` (one statement, no else), `loop <n>:`, `+ - * /`, `>`, `<`, `==`, and no comments.

Contributors: [ISHANT57](https://github.com/ISHANT57), [Pinkyrana398](https://github.com/Pinkyrana398), [sandhyakaushal](https://github.com/sandhyakaushal).

## Tech stack

- Java 17, Spring Boot 3.2 (spring-boot-starter-web), Maven
- Plain HTML, CSS and JavaScript front end (`springboot/src/main/resources/static/index.html`)
- Docker and Render config (`springboot/Dockerfile`, `render.yaml`)

## How to run

Requires JDK 17 and Maven 3.9+.

```bash
cd springboot
mvn package -DskipTests
java -jar target/zara-interpreter-1.0.0.jar
```

Open http://localhost:8080 (set `PORT` to change it). Or with Docker:

```bash
cd springboot
docker build -t zara-ide .
docker run -p 10000:10000 zara-ide
```

The command-line interpreter in `src/` runs on its own:

```bash
javac -d out src/*.java
java -cp out Main examples/program1_arithmetic.zara
```
