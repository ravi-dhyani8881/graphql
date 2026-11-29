FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE60-0.0.1-SNAPSHOT.jar FEBE60-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE60/target/FEBE60-0.0.1-SNAPSHOT.jar FEBE60-0.0.1-SNAPSHOT.jar

ADD target/FEBE60-0.0.1-SNAPSHOT.jar FEBE60-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE60/0.0.1-SNAPSHOT/FEBE60-0.0.1-SNAPSHOT.jar FEBE60-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE60-0.0.1-SNAPSHOT.jar"]
