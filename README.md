# multi-stage-docker

A small Java "Hello World" app packaged with a multi-stage Dockerfile, so the final image contains only the JRE and the compiled class, not the JDK or source code.

## What I built

- `App.java`: a minimal Java class that prints a success message from inside the container.
- `Dockerfile` with two stages:
  1. **build** (`eclipse-temurin:21-jdk-alpine`): copies the source and compiles it with `javac`.
  2. **runtime** (`eclipse-temurin:21-jre-alpine`): copies only `App.class` from the build stage and runs it with `java`.
- Image tagged `javaapp:latest`, about 77 MB of content size (295 MB on disk).

## Build and run

```bash
docker build -t javaapp .
docker run javaapp:latest
```

Expected output:

```
Success! Running inside a lightweight multi-stage container.
```

## Dockerfile

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS build
WORKDIR /build
COPY . .
RUN javac App.java

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /build/App.class /app/
CMD ["java", "App"]
```

## What broke along the way

1. **Misspelled base image tags.** I wrote `21-jdk-alphine` and `21-jre-alphine`. Docker could not find them. The correct tag is `alpine`.
2. **Wrong source filename.** I used `javac app.java`, but the file was `app.java`, which failed with "file not found" because the file was named `App.java` on disk (case-sensitive on Linux). I renamed the file with `mv app.java App.java`.
3. **Public class name mismatch.** Java requires a public class to live in a file with the same name. `public class App` had to be in `App.java`, not `app.java`. This is the same root cause as item 2.
4. **Wrong `java` argument.** I ran `java app.class`, then `java App.class`. The `java` command takes the class name without the `.class` extension, so the correct form is `java App`. This is what the final `CMD` uses.

## Lessons

- Docker tags are exact strings. Check spelling against the registry.
- Java class names are case-sensitive and must match the filename.
- `java` takes a class name, not a file path.
