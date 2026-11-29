FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE30-0.0.1-SNAPSHOT.jar FEBE30-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE30/target/FEBE30-0.0.1-SNAPSHOT.jar FEBE30-0.0.1-SNAPSHOT.jar

ADD target/FEBE30-0.0.1-SNAPSHOT.jar FEBE30-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE30/0.0.1-SNAPSHOT/FEBE30-0.0.1-SNAPSHOT.jar FEBE30-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE30-0.0.1-SNAPSHOT.jar"]
