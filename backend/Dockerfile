FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /app
COPY .mvn/settings.xml /root/.m2/settings.xml
COPY pom.xml .
COPY src ./src

# Retry dependency resolution in case the Maven mirror is temporarily unavailable.
RUN for attempt in 1 2 3 4 5; do \
      if mvn -B -ntp -DskipTests package; then \
        exit 0; \
      fi; \
      if [ "$attempt" -eq 5 ]; then \
        echo "Maven build failed after 5 attempts."; \
        exit 1; \
      fi; \
      delay=$((attempt * 30)); \
      echo "Maven build attempt $attempt failed; retrying in $delay seconds..."; \
      sleep "$delay"; \
    done

FROM eclipse-temurin:25-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
