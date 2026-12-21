# Etapa 1: Build - compila el proyecto con Maven
FROM eclipse-temurin:21-jdk-alpine AS build
# Espejo opcional de Maven Central (lo usa el CI para evitar HTTP 429).
# Sin estos argumentos se descarga directo desde Maven Central.
ARG MVNW_REPOURL
ARG MAVEN_MIRROR_URL
RUN if [ -n "$MAVEN_MIRROR_URL" ]; then mkdir -p /root/.m2 && printf '<settings><mirrors><mirror><id>mirror</id><url>%s</url><mirrorOf>central</mirrorOf></mirror></mirrors></settings>' "$MAVEN_MIRROR_URL" > /root/.m2/settings.xml; fi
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