############################################
# Stage 1: Build the application
############################################
FROM eclipse-temurin:17-jdk-alpine AS build

# Install Maven (avoid mvnw issues)
RUN apk add --no-cache maven

# Set working directory
WORKDIR /app

# Copy only pom.xml first (for caching)
COPY pom.xml .

# Download dependencies
RUN mvn dependency:go-offline -B

# Copy source code
COPY src src

# Package the application (skip tests for faster build)
RUN mvn package -DskipTests

############################################
# Stage 2: Runtime image
############################################
FROM eclipse-temurin:17-jdk-alpine

# Create app directory
WORKDIR /app

# Copy the built JAR
COPY --from=build /app/target/*.jar app.jar

# Expose backend port
EXPOSE 8080

# Run Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]
