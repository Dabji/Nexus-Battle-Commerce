# 🤝 Cómo contribuir / Contributing

---

# 🇪🇸 Español

Gracias por tu interés. **Nexus Battles VI** fue un proyecto académico de la UPB y su desarrollo principal terminó en octubre de 2026. Aun así, son bienvenidas las correcciones, las mejoras de documentación y las preguntas.

## Antes de empezar

- Los issues de los 15 repositorios se llevan en [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Para un error o una idea, abre uno allí e indica que es de `Nexus-Battle-Commerce`.
- Una vulnerabilidad **no** va en un issue: sigue la [política de seguridad](SECURITY.md).
- Al participar aceptas el [código de conducta](CODE_OF_CONDUCT.md).

## Flujo de trabajo

1. Haz un _fork_ y crea una rama desde `develop`.
2. Nombra la rama según el cambio: `feat/…`, `fix/…`, `docs/…`, `test/…` o `refactor/…`.
3. Escribe los commits con [Conventional Commits](https://www.conventionalcommits.org/es/): `fix(commerce): corregir …`.
4. Abre el Pull Request hacia `develop`, no hacia `main`.

## Comprueba tu cambio

```bash
npm ci
npm run lint
npm run format:check
npm run typecheck
npm run test:coverage
npm run build
```

La cobertura mínima es del **80 %**: por debajo, el comando falla.

## Reglas de arquitectura

- El dominio (`src/domain`) no importa NestJS, SDK de AWS, ORM, HTTP ni drivers de base de datos.
- La capa de aplicación (`src/application`) depende de sus puertos, nunca de adaptadores concretos.
- La elección de implementaciones ocurre exclusivamente en `src/infrastructure/bootstrap`.
- Los casos de uso son clases planas sin decoradores: se registran con fábricas explícitas y no dependen del framework.
- No se accede a la base de datos de otro servicio, ni directamente ni mediante claves foráneas.
- No se comparten entidades de dominio entre servicios a través de un paquete común.

Estas restricciones se verifican en CI mediante reglas de ESLint. Un cambio que las incumpla no puede integrarse.

## Pruebas

- Pruebas unitarias con Jest para dominio, aplicación y adaptadores.
- Pruebas de integración con Supertest contra la aplicación NestJS real, sin sustituir adaptadores.
- No se admiten pruebas vacías, pruebas que solo afirman `true`, ni pruebas deshabilitadas sin justificación en el Pull Request.

## Qué esperamos de un Pull Request

- Un solo tema, con una descripción de **qué** cambia y **por qué**.
- Pruebas que fallarían sin tu cambio.
- Nada presentado como terminado si no lo está.
- Ni contraseñas, ni claves, ni tokens, ni datos personales.

---

---

# 🇺🇸 English

Thanks for your interest. **Nexus Battles VI** was an academic project at UPB and its main development ended in October 2026. Fixes, documentation improvements and questions are still welcome.

1. Issues for all 15 repositories live in [Management](https://github.com/Dabji/Nexus-Battle-Management/issues). Open one there first for bugs and ideas, and say it is about `Nexus-Battle-Commerce`. Report vulnerabilities through the [security policy](SECURITY.md) instead.
2. Fork the repository and branch from `develop`: `feat/…`, `fix/…`, `docs/…`.
3. Use [Conventional Commits](https://www.conventionalcommits.org/).
4. Run the checks listed above.
5. Open the pull request against `develop`. One topic per pull request, with tests that would fail without your change.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Never include passwords, keys, tokens or personal data.
