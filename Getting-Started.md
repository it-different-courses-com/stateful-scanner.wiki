# Getting Started with StatefulScanner

> Complete setup guide to get your development environment ready and run your first scan

---

## Table of Contents

- [System Requirements](#system-requirements)
- [Installation Steps](#installation-steps)
  - [1. Install Java 21](#1-install-java-21)
  - [2. Install Maven](#2-install-maven)
  - [3. Install PostgreSQL](#3-install-postgresql)
  - [4. Clone the Repository](#4-clone-the-repository)
  - [5. Configure the Application](#5-configure-the-application)
- [Running Your First Scan](#running-your-first-scan)
- [Development Environment Setup](#development-environment-setup)
- [Common Issues](#common-issues)
- [Next Steps](#next-steps)

---

## System Requirements

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Operating System** | Windows 10+, macOS 11+, or Linux (Ubuntu 20.04+) |
| **CPU** | 2 cores (4+ cores recommended for high concurrency) |
| **RAM** | 4 GB (8 GB+ recommended) |
| **Disk Space** | 5 GB free space |
| **Java** | JDK 21 or higher (Eclipse Temurin recommended) |
| **Maven** | 3.9.0 or higher |
| **PostgreSQL** | 16.0 or higher (or use Docker) |
| **Docker** | Latest (optional but recommended for local PostgreSQL) |

### Recommended Setup

For the best development experience:
- **16 GB RAM**: Enables running backend, frontend, database, and IDE simultaneously
- **SSD Storage**: Faster build times and database performance
- **Multi-core CPU**: Better performance when testing high-concurrency scans

---

## Installation Steps

### 1. Install Java 21

#### Option A: Using SDKMAN (Recommended for macOS/Linux)

```bash
# Install SDKMAN
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Install Java 21 (Eclipse Temurin)
sdk install java 21.0.1-tem

# Verify installation
java --version
# Output: openjdk 21.0.1 2023-10-17
```

#### Option B: Manual Installation

**Windows:**
1. Download Eclipse Temurin JDK 21 from https://adoptium.net/
2. Run the installer and follow the wizard
3. Add `JAVA_HOME` environment variable pointing to installation directory
4. Add `%JAVA_HOME%\bin` to PATH

**macOS:**
```bash
# Using Homebrew
brew install openjdk@21

# Add to PATH (add to ~/.zshrc or ~/.bash_profile)
export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"
```

**Linux (Ubuntu/Debian):**
```bash
# Add Adoptium repository
wget -O - https://packages.adoptium.net/artifactory/api/gpg/key/public | sudo apt-key add -
echo "deb https://packages.adoptium.net/artifactory/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/adoptium.list

# Install Java 21
sudo apt update
sudo apt install temurin-21-jdk

# Verify
java --version
```

### 2. Install Maven

#### Option A: Using Package Manager

```bash
# macOS
brew install maven

# Linux (Ubuntu/Debian)
sudo apt install maven

# Windows (using Chocolatey)
choco install maven
```

#### Option B: Manual Installation

1. Download Maven 3.9+ from https://maven.apache.org/download.cgi
2. Extract to a directory (e.g., `/opt/maven` or `C:\Program Files\Maven`)
3. Add `M2_HOME` environment variable
4. Add `%M2_HOME%\bin` (Windows) or `$M2_HOME/bin` (Unix) to PATH

**Verify installation:**
```bash
mvn --version
# Output: Apache Maven 3.9.x
```

### 3. Install PostgreSQL

#### Option A: Using Docker (Recommended)

Create a `docker-compose.yml` file in your project root:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    container_name: stateful-scanner-db
    environment:
      POSTGRES_DB: stateful_scanner
      POSTGRES_USER: scanner_user
      POSTGRES_PASSWORD: scanner_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U scanner_user -d stateful_scanner"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

Start PostgreSQL:
```bash
docker-compose up -d postgres

# Verify it's running
docker-compose ps
```

#### Option B: Native Installation

**macOS:**
```bash
brew install postgresql@16
brew services start postgresql@16

# Create database
createdb stateful_scanner
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt install postgresql-16
sudo systemctl start postgresql
sudo systemctl enable postgresql

# Create user and database
sudo -u postgres psql
postgres=# CREATE USER scanner_user WITH PASSWORD 'scanner_password';
postgres=# CREATE DATABASE stateful_scanner OWNER scanner_user;
postgres=# \q
```

**Windows:**
Download and install from https://www.postgresql.org/download/windows/

### 4. Clone the Repository

```bash
# Using HTTPS
git clone https://github.com/your-username/stateful-scanner.git
cd stateful-scanner

# Or using SSH
git clone git@github.com:your-username/stateful-scanner.git
cd stateful-scanner

# Verify project structure
ls -la
# You should see: pom.xml, src/, docker-compose.yml, etc.
```

### 5. Configure the Application

Create `src/main/resources/application.yml`:

```yaml
spring:
  application:
    name: stateful-scanner

  datasource:
    url: jdbc:postgresql://localhost:5432/stateful_scanner
    username: scanner_user
    password: scanner_password
    driver-class-name: org.postgresql.Driver

  jpa:
    hibernate:
      ddl-auto: validate  # Use Flyway for schema management
    show-sql: false  # Set to true for debugging
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.PostgreSQLDialect

  flyway:
    enabled: true
    baseline-on-migrate: true
    locations: classpath:db/migration

server:
  port: 8080

logging:
  level:
    com.statefulscanner: DEBUG
    org.springframework.web: INFO
    org.hibernate: INFO
```

---

## Running Your First Scan

### Step 1: Build the Application

```bash
# Clean and package
./mvnw clean package

# Verify JAR was created
ls -l target/stateful-scanner-*.jar
```

### Step 2: Run Database Migrations

Flyway will run automatically on application startup. To verify:

```bash
# Start the application
java -jar target/stateful-scanner-*.jar

# Check logs for Flyway migration
# You should see: "Successfully applied X migration(s)"
```

### Step 3: Run a Basic Scan

```bash
# Scan a target with a small wordlist
java -jar target/stateful-scanner.jar \
  --url https://example.com \
  --wordlist wordlists/common.txt \
  --rate 100 \
  --output scan-results.json

# Example output:
# [INFO] Starting scan of https://example.com
# [INFO] Loaded 1000 entries from wordlist
# [INFO] Rate limit: 100 requests/second
# [PROGRESS] 234/1000 (23%) - Found: 12 - Elapsed: 2.5s
# [PROGRESS] 500/1000 (50%) - Found: 28 - Elapsed: 5.1s
# [PROGRESS] 1000/1000 (100%) - Found: 45 - Elapsed: 10.2s
# [SUCCESS] Scan complete: 45 results found in 10.2 seconds
# [INFO] Results exported to scan-results.json
```

### Step 4: View Results

```bash
# Pretty-print JSON results
cat scan-results.json | jq '.'

# Filter for 200 OK responses
cat scan-results.json | jq '.results[] | select(.status == 200)'

# Count results by status code
cat scan-results.json | jq '.results | group_by(.status) | map({status: .[0].status, count: length})'
```

---

## Development Environment Setup

### IDE Configuration

#### IntelliJ IDEA (Recommended)

1. **Import Project:**
   - File → Open → Select `pom.xml`
   - Check "Import Maven projects automatically"
   - Set Project SDK to Java 21

2. **Enable Annotation Processing:**
   - Settings → Build, Execution, Deployment → Compiler → Annotation Processors
   - Check "Enable annotation processing"

3. **Install Plugins:**
   - Lombok Plugin (if using Lombok)
   - Spring Boot Plugin
   - Database Tools (for PostgreSQL)

4. **Configure Run Configuration:**
   - Run → Edit Configurations → Add New → Spring Boot
   - Main class: `com.statefulscanner.StatefulScannerApplication`
   - VM options: `-Dspring.profiles.active=dev`

#### VS Code

1. **Install Extensions:**
   - Extension Pack for Java (Microsoft)
   - Spring Boot Extension Pack
   - Docker
   - PostgreSQL

2. **Configure `launch.json`:**
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Spring Boot",
      "request": "launch",
      "mainClass": "com.statefulscanner.StatefulScannerApplication",
      "projectName": "stateful-scanner"
    }
  ]
}
```

### Database Tools

#### pgAdmin (GUI Tool)

```bash
# macOS
brew install --cask pgadmin4

# Linux
sudo apt install pgadmin4

# Windows
# Download from https://www.pgadmin.org/download/
```

Connect to your database:
- Host: localhost
- Port: 5432
- Database: stateful_scanner
- Username: scanner_user
- Password: scanner_password

#### psql (Command Line)

```bash
# Connect to database
psql -h localhost -U scanner_user -d stateful_scanner

# List tables
\dt

# View Flyway migration history
SELECT * FROM flyway_schema_history ORDER BY installed_rank;

# View scan results
SELECT id, target_url, status, created_at FROM scans LIMIT 10;

# Exit
\q
```

### Testing Setup

```bash
# Run unit tests
./mvnw test

# Run integration tests (requires Docker)
./mvnw verify -P integration-tests

# Run specific test
./mvnw test -Dtest=ScanServiceTest

# Run with coverage report
./mvnw test jacoco:report
# View report at: target/site/jacoco/index.html
```

---

## Common Issues

### Issue 1: "JAVA_HOME is not set"

**Solution:**
```bash
# Find Java installation
which java
# Output: /usr/local/opt/openjdk@21/bin/java

# Set JAVA_HOME (add to ~/.zshrc or ~/.bash_profile)
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
```

### Issue 2: PostgreSQL Connection Refused

**Symptoms:**
```
org.postgresql.util.PSQLException: Connection to localhost:5432 refused
```

**Solutions:**
```bash
# Check if PostgreSQL is running
docker-compose ps postgres
# Or for native install
pg_isready -h localhost -p 5432

# Start PostgreSQL
docker-compose up -d postgres
# Or
brew services start postgresql@16

# Verify credentials in application.yml match database
```

### Issue 3: Maven Build Fails

**Symptoms:**
```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin
```

**Solutions:**
```bash
# Verify Java version
java --version
# Should show Java 21

# Clear Maven cache
rm -rf ~/.m2/repository

# Rebuild
./mvnw clean install -U
```

### Issue 4: Flyway Migration Fails

**Symptoms:**
```
FlywayException: Validate failed: Migration checksum mismatch
```

**Solutions:**
```bash
# Option 1: Repair Flyway metadata
./mvnw flyway:repair

# Option 2: Reset database (DESTRUCTIVE - loses data)
dropdb stateful_scanner && createdb stateful_scanner

# Option 3: Baseline on existing schema
./mvnw flyway:baseline
```

### Issue 5: Out of Memory Errors

**Symptoms:**
```
java.lang.OutOfMemoryError: Java heap space
```

**Solutions:**
```bash
# Increase heap size
java -Xmx4g -jar target/stateful-scanner.jar

# Or set in MAVEN_OPTS
export MAVEN_OPTS="-Xmx4g"
./mvnw spring-boot:run
```

---

## Next Steps

Now that you have StatefulScanner running, you can:

1. **[[Learn the Architecture]]** - Understand the system design and technical decisions
2. **[[Start Milestone 1]]** - Build the CLI scanner with virtual threads
3. **[[Read the Backend Guide]]** - Learn Spring Boot patterns and best practices
4. **[[Explore the API Reference]]** - Understand the REST API endpoints
5. **[[Review Requirements]]** - See detailed prerequisites for each milestone

---

## Quick Reference

### Useful Commands

```bash
# Start PostgreSQL
docker-compose up -d postgres

# Build application
./mvnw clean package

# Run application
java -jar target/stateful-scanner-*.jar

# Run tests
./mvnw test

# Run with Spring Boot
./mvnw spring-boot:run

# Check database
psql -h localhost -U scanner_user -d stateful_scanner

# View logs
tail -f logs/stateful-scanner.log

# Stop all services
docker-compose down
```

### Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Maven dependencies and build configuration |
| `src/main/resources/application.yml` | Spring Boot configuration |
| `src/main/resources/db/migration/` | Flyway database migrations |
| `docker-compose.yml` | Local development services |
| `.env` | Environment variables (create from `.env.example`) |

---

**Need Help?** Check the [[Common Issues]] page or ask in GitHub Discussions.

**Ready to build?** Start with [[Milestone 1: CLI Foundation]]
