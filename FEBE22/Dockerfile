FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE22-0.0.1-SNAPSHOT.jar FEBE22-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE22/target/FEBE22-0.0.1-SNAPSHOT.jar FEBE22-0.0.1-SNAPSHOT.jar

ADD target/FEBE22-0.0.1-SNAPSHOT.jar FEBE22-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE22/0.0.1-SNAPSHOT/FEBE22-0.0.1-SNAPSHOT.jar FEBE22-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE22-0.0.1-SNAPSHOT.jar"]
