FROM eclipse-temurin:22-jdk

WORKDIR /app

COPY target/job-portal.jar app.jar

EXPOSE 8085

ENTRYPOINT ["java","-jar","app.jar"]