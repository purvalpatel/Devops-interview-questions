# How Caching helps to speedup CI builds?
Caching speeds up CI/CD builds by reusing previously generated files, dependencies, and build layers instead of downloading or rebuilding everything from scratch on every pipeline execution.

### 1. Without caching vs with caching
Suppose your application is a Node.js project.

A typical CI pipeline performs:
1. Clone Git repository.
2. Install Node.js dependencies (`npm install`).
3. Compile application (npm run build).
4. Build Docker image.
5. Push image to registry.

### Without caching:

Every pipeline execution repeats all steps.
```
Build 1:  Clone → npm install → Build → Docker → Push
Build 2:  Clone → npm install → Build → Docker → Push
Build 3:  Clone → npm install → Build → Docker → Push
```

### With caching:

Previously downloaded dependencies and unchanged Docker layers are reused.
```
Build 1:  Clone → npm install → Build → Docker → Push
Build 2:  Clone → Cache Hit → Build → Docker → Push
Build 3:  Clone → Cache Hit → Build → Docker → Push
```
### 2. Different types of caching in CI/CD

| Cache Type | What gets cached? | Benefit |
|---|---|---|
| Dependency Cache | npm, pip, Maven packages | Avoid downloading dependencies repeatedly |
| Docker Layer Cache | Previously built Docker layers | Avoid rebuilding unchanged layers |
| Compiler Cache | Compiled object files | Avoid recompiling unchanged code |
| Build Artifact Cache | Generated binaries and assets | Reuse previously generated outputs |
| Remote Build Cache | Build layers stored remotely | Share cache across CI runners |

### Optimized Dockerfile
```
FROM node:20-alpine

WORKDIR /app

# Copy dependency definitions first
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy application source
COPY . .

# Build application
RUN npm run build

CMD ["npm", "start"]
```

### Github Actions dependency caching:
```
name: Node CI

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build application
        run: npm run build
```
### Docker Buildkit Cache
For Docker image builds, you can also use remote layer caching.
```
docker buildx build \
  --cache-from=type=registry,ref=docker.merai.app/myapp:buildcache \
  --cache-to=type=registry,ref=docker.merai.app/myapp:buildcache,mode=max \
  -t docker.merai.app/myapp:latest \
  --push .
```


> That's approximately 68% reduction in build time.

## Best practices for CI caching
1. Use dependency lockfiles (package-lock.json, requirements.txt, etc.) for cache keys.
2. Cache dependencies separately from application source code.
3. Use Docker BuildKit for Docker layer caching.
4. Use remote cache when CI runners are temporary.
5. Invalidate caches when dependencies or build environments change.
6. Periodically clean old caches to control storage consumption.
