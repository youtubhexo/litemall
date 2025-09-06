FROM java:8-jdk-alpine
COPY target/litemall-all-0.1.0-exec.jar litemall.jar
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","litemall.jar"]