# Healink · Backend

API de Healink, una plataforma para campañas de salud cardiovascular en zonas rurales de Caldas. Proyecto del curso Proyecto Integrador de la Universidad de Caldas, 2025-1.

**Frontend:** [OverHCV/Next-Front](https://github.com/OverHCV/Next-Front)

## Qué hace

- Las entidades de salud postulan campañas y registran a sus médicos, auxiliares y embajadores.
- Los embajadores inscriben pacientes, y cada paciente responde un triaje inicial.
- Un modelo de IA estima el riesgo cardiovascular en 5 niveles, y con él se priorizan las citaciones.
- Los médicos atienden las citaciones y registran datos clínicos, diagnósticos y prescripciones.
- Cuando una cita se marca como atendida, el backend avisa a n8n, que genera con LLM los seguimientos y cuestionarios para ese paciente.

## Stack

- Java 17, Spring Boot 3.2, Spring Security con JWT
- PostgreSQL, con scripts SQL versionados en `src/main/resources/db`
- MapStruct, Lombok y springdoc-openapi (Swagger UI)
- n8n con modelos de lenguaje (Groq y Gemini) para seguimientos y cuestionarios
- Docker, Render y GitHub Actions; H2 para las pruebas

## Cómo correrlo

1. Define estas variables de entorno: `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` y `JWT_SECRET`.
2. Ejecuta `mvn spring-boot:run`.
3. Abre la documentación de la API en `/swagger-ui/index.html`.
4. Para los flujos de n8n, sigue [n8n-local/README.md](n8n-local/README.md).

Pruebas: `mvn test`.

## Equipo

[OverHCV](https://github.com/OverHCV) · [julio03-student](https://github.com/julio03-student) · [camian0](https://github.com/camian0) · [JuanDaDiaz1005](https://github.com/JuanDaDiaz1005)
