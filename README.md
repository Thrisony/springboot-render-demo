# Spring Boot + Render Demo

This is a minimal Spring Boot project you can deploy on [Render](https://render.com).

## Local Run
```bash
./mvnw spring-boot:run
# open http://localhost:8080
```

## Deploy on Render (Blueprint)
1. Push this repo to GitHub.
2. On Render dashboard → **New +** → **Blueprint** → pick your repo → Deploy.
3. Render will use `render.yaml`:
   - Build: `./mvnw clean package -DskipTests`
   - Start: `java -jar target/demo-0.0.1-SNAPSHOT.jar`

## Deploy on Render (Manual)
1. On Render → **New + → Web Service** → select your GitHub repo.
2. Environment: Java
3. Build Command: `./mvnw clean package -DskipTests`
4. Start Command: `java -jar target/demo-0.0.1-SNAPSHOT.jar`
5. Deploy.
