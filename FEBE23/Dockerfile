FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE23-0.0.1-SNAPSHOT.jar FEBE23-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE23/target/FEBE23-0.0.1-SNAPSHOT.jar FEBE23-0.0.1-SNAPSHOT.jar

ADD target/FEBE23-0.0.1-SNAPSHOT.jar FEBE23-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE23/0.0.1-SNAPSHOT/FEBE23-0.0.1-SNAPSHOT.jar FEBE23-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE23-0.0.1-SNAPSHOT.jar"]
