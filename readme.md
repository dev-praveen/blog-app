# Blog App

A small Java blog application built with Spring Boot and the Beansprout blog starter. Blog posts are written as Markdown files, with front matter for metadata such as the title, publication date, and tags. The application is configured with a blog title, description, and author in `src/main/resources/application.yml`.

## Requirements

- Java 25
- No separate Maven installation is needed; the project includes the Maven Wrapper.

## Run locally

From the project root, start the application with the Maven Wrapper.
In PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS or Linux:

```shell
./mvnw spring-boot:run
```

The application uses Spring Boot's default port, `8080`. Open [http://localhost:8080](http://localhost:8080) in a browser.

## Build and test

Run the full Maven verification lifecycle, including tests. In PowerShell:

```powershell
.\mvnw.cmd clean verify
```

On macOS or Linux:

```shell
./mvnw clean verify
```

To create and run the executable Spring Boot JAR:

```powershell
.\mvnw.cmd clean package
java -jar target/blog-app-0.0.1-SNAPSHOT.jar
```

On macOS or Linux, replace `.\mvnw.cmd` with `./mvnw`.

## Writing posts

Add Markdown posts under `src/main/resources/posts/`. A post can include YAML front matter between `---` markers, followed by its Markdown content. For example:

```markdown
---
title: A Post Title
date: 2026-12-19
tags: [java, spring boot]
---

Write the post content here.
```

The post directory and reload behavior are configured by `beansprout.posts` in `src/main/resources/application.yml`. The current configuration reads from `file:src/main/resources/posts/` and enables reloading, which is convenient during local development.

## Configuration

Update the `beansprout` section in `src/main/resources/application.yml` to set the blog title, description, author, and post settings. Spring Boot configuration can also be overridden using standard external configuration when running the application.