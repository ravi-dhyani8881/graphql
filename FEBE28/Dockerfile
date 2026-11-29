FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE28-0.0.1-SNAPSHOT.jar FEBE28-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE28/target/FEBE28-0.0.1-SNAPSHOT.jar FEBE28-0.0.1-SNAPSHOT.jar

ADD target/FEBE28-0.0.1-SNAPSHOT.jar FEBE28-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE28/0.0.1-SNAPSHOT/FEBE28-0.0.1-SNAPSHOT.jar FEBE28-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE28-0.0.1-SNAPSHOT.jar"]
