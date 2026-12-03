# Helm template for Quarkus application

Default helm template for OneCX Quarkus application.

## Add to Quarkus apps

Add latest `0.x.x` version.

```yaml
dependencies:
  - name: helm-quarkus-app
    alias: app
    version: ^0
    repository: oci://ghcr.io/onecx/charts
```

### Config maps

- inject_maps - inject custom map environment variables

### Secrets

- env_secrets - map of env key and value which will be put in the secrets `{{ .Release.Name }}-{{ .Values.name | default .Chart.Name }}-env`

### Keycloak client scopes

Set `operator.keycloak.client.spec.kcConfig.defaultClientScopeDefinitions` or
`optionalClientScopeDefinitions` to define scopes with protocol mappers:

```yaml
operator:
  keycloak:
    client:
      enabled: true
      spec:
        kcConfig:
          defaultClientScopes:
            - profile
          defaultClientScopeDefinitions:
            - name: application-context
              protocolMappers:
                - name: application
                  protocolMapper: oidc-hardcoded-claim-mapper
                  config:
                    claim.name: application
                    claim.value: my-application
                    jsonType.label: String
                    access.token.claim: "true"
```

Definitions create missing realm scopes only; existing scopes are reused without
updating their configuration. Omit a definition list to retain the operator's scope
defaults; set it to `[]` to override those defaults with an empty list.

### Database

The password for the database is store in the `{{ .Release.Name }}-{{ .Values.name | default .Chart.Name }}-db-config` secrets.

The database is created by the `tkit-db-operator`

#### Default configuration

External database.

- global.host, global.port will be use to setup the JDBC connection.
- Username, password and database will be set to Release.Name

```
app:
  image:
    repository: "onecx/onecx-app"
  db:
    enabled: true
```
