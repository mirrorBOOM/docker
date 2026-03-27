FROM eclipse-temurin:21-jdk-alpine

LABEL version="1.0.0"
LABEL description="Java Calculator"

WORKDIR /app

COPY . /app

RUN javac calc.java

CMD ["java", "calc"]