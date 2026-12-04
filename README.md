# OpenAPI-specifikation för portal-admin BFF

Beskriver API:t mellan `rimfrost-portal-admin-fe` och `rimfrost-portal-admin-bff`.

- BFF:en ska implementera det genererade interfacet från `rimfrost-portal-admin-bff-openapi-jaxrs-spec` (Maven).
- Ett GitHub-workflow i detta repo ska generera TypeScript-typer från `openapi.yaml` till en artefakt som FE:n använder, när API:t ändras.
