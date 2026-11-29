# diq-platform-libs

Shared Spring Boot 3.4 / Java 21 platform starters for **DisputeIQ**, built with Gradle 8.10.2.

## Modules

- `diq-common-starter`: Shared multi-tenant primitives (`TenantId`, `TenantContext` backed by `ScopedValue`, `TenantAware`), HTTP correlation headers (`CorrelationHeaders`), and standardized error/observability wiring used by all Java microservices.

## Build & Publish to Maven Local

```powershell
Set-Location D:\Projects\disputeiq\diq-platform-libs
.\gradlew.bat check publishToMavenLocal --no-daemon
```
