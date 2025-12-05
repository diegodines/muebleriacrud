# Etapa 1: Construcción (Build)
# IMPORTANTE: Usamos una imagen que tenga Maven Y Java (maven:3.9-eclipse-temurin-21)
FROM maven:3.9.6-eclipse-temurin-21 AS build
WORKDIR /app

# Copiamos archivos necesarios
COPY pom.xml .
COPY src ./src

# Ahora sí funcionará 'mvn' porque la imagen base lo incluye
RUN mvn clean package -DskipTests

# Etapa 2: Ejecución (Run)
# Para correr la app, seguimos usando la imagen ligera solo con JDK (JRE también serviría)
FROM eclipse-temurin:21.0.3_9-jdk AS run
WORKDIR /app
    
# Copiar el jar generado en la etapa anterior
COPY --from=build /app/target/*.jar app.jar

# Exponer el puerto 8081
EXPOSE 8081

# Comando de inicio
ENTRYPOINT ["java", "-jar", "app.jar"]