FROM gradle:jdk17-alpine AS build
WORKDIR /app

COPY build.gradle settings.gradle gradlew ./
COPY gradle ./gradle
RUN chmod +x gradlew
COPY src ./src

COPY src ./src
RUN ./gradlew bootJar --no-daemon

