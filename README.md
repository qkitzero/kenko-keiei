# kenko-keiei

- [kenko-keiei Frontend](https://github.com/qkitzero/kenko-keiei-frontend)
- [Auth Service](https://github.com/qkitzero/auth-service)
- [User Service](https://github.com/qkitzero/user-service)
- [Fitness Service](https://github.com/qkitzero/fitness-service)
- [Logging Service](https://github.com/qkitzero/logging-service)

```mermaid
flowchart TD
    user(User)

    subgraph gcp[GCP]
        subgraph cloud_run[Cloud Run]
            frontend(kenko-keiei)
            auth_service(Auth Service)
            auth_service_gateway(Auth Service Gateway)
            user_service(User Service)
            user_service_gateway(User Service Gateway)
            fitness_service(Fitness Service)
            fitness_service_gateway(Fitness Service Gateway)
            logging_service(Logging Service)
        end
    end

    subgraph external[External]
        auth0(Auth0)
        user_db[(User DB)]
        fitness_db[(Fitness DB)]
        logging_db[(Logging DB)]
    end

    user --> frontend

    frontend --> auth0
    frontend --> auth_service_gateway --> auth_service --> auth0
    frontend --> user_service_gateway --> user_service
    frontend --> fitness_service_gateway --> fitness_service

    user_service --> auth_service
    logging_service --> auth_service
    fitness_service --> auth_service
    fitness_service --> logging_service

    user_service --> user_db
    fitness_service --> fitness_db
    logging_service --> logging_db
```
