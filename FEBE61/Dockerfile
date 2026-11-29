FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE61-0.0.1-SNAPSHOT.jar FEBE61-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE61/target/FEBE61-0.0.1-SNAPSHOT.jar FEBE61-0.0.1-SNAPSHOT.jar

ADD target/FEBE61-0.0.1-SNAPSHOT.jar FEBE61-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE61/0.0.1-SNAPSHOT/FEBE61-0.0.1-SNAPSHOT.jar FEBE61-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE61-0.0.1-SNAPSHOT.jar"]
