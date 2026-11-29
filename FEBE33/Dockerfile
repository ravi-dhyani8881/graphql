FROM eclipse-temurin:17-jre-focal
EXPOSE 8082
# ADD target/FEBE33-0.0.1-SNAPSHOT.jar FEBE33-0.0.1-SNAPSHOT.jar

# ADD /home/runner/work/graphql/graphql/FEBE33/target/FEBE33-0.0.1-SNAPSHOT.jar FEBE33-0.0.1-SNAPSHOT.jar

ADD target/FEBE33-0.0.1-SNAPSHOT.jar FEBE33-0.0.1-SNAPSHOT.jar

# ADD /home/runner/.m2/repository/com/spring/graph/FEBE33/0.0.1-SNAPSHOT/FEBE33-0.0.1-SNAPSHOT.jar FEBE33-0.0.1-SNAPSHOT.jar
# /home/runner/.m2/repository/com/spring/graph/Prototype/0.0.1-SNAPSHOT/Prototype-0.0.1-SNAPSHOT.jar
ENTRYPOINT ["java", "-jar", "FEBE33-0.0.1-SNAPSHOT.jar"]
