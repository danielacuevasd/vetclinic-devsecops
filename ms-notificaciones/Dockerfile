# Etapa 1: Build - compila el proyecto con Maven
FROM eclipse-temurin:21-jdk-alpine AS build
# Permite al CI descargar Maven desde un espejo (por defecto, Maven Central).
ARG MVNW_REPOURL
WORKDIR /app
COPY .mvn/ .mvn
COPY mvnw pom.xml ./
RUN chmod +x mvnw
RUN ./mvnw dependency:go-offline -B
COPY src ./src
# Los tests se ejecutan en el CI (.github/workflows/ci.yml) antes de construir
# la imagen; aquí se omiten porque los tests de contexto necesitan MySQL.
RUN ./mvnw clean package -DskipTests

# Etapa 2: Run - imagen liviana que solo ejecuta el jar
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/ms-notificaciones-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 9090
ENTRYPOINT ["java", "-jar", "app.jar"]