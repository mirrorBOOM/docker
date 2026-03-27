FROM eclipse-temurin:21-jdk-alpine

LABEL version="1.0.0"
LABEL description="Java Guessing Game"

WORKDIR /app

COPY . /app

RUN javac game.java

CMD ["java", "game"]