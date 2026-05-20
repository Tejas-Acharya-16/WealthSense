FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Create non-root user for security
RUN addgroup -S wealthsense && \
    adduser -S wealthsense -G wealthsense

COPY target/*.jar app.jar
RUN chown wealthsense:wealthsense app.jar

USER wealthsense
EXPOSE 8080 10000

# Render.com uses its own health checks via dashboard settings

ENTRYPOINT ["java", \
  "-XX:+UseContainerSupport", \
  "-XX:MaxRAMPercentage=75.0", \
  "-Djava.security.egd=file:/dev/./urandom", \
    "-jar", "app.jar"]
