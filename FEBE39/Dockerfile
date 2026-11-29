FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE39-0.0.1-SNAPSHOT.jar FEBE39-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE39/target/FEBE39-0.0.1-SNAPSHOT.jar FEBE39-0.0.1-SNAPSHOT.jar

ADD target/FEBE39-0.0.1-SNAPSHOT.jar FEBE39-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE39/0.0.1-SNAPSHOT/FEBE39-0.0.1-SNAPSHOT.jar FEBE39-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE39-0.0.1-SNAPSHOT.jar"]
