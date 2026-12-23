# 🔒 Política de seguridad / Security Policy

---

# 🇪🇸 Español

## Versiones

| Versión              | Estado                                    |
| -------------------- | ----------------------------------------- |
| `main`               | Recibe correcciones, según disponibilidad |
| Versiones anteriores | Sin soporte                               |

**Commerce** es parte de un proyecto académico terminado. No hay un tiempo de respuesta garantizado.

## Reportar una vulnerabilidad

**No abras un issue público.** Usa el [reporte privado de GitHub](https://github.com/Dabji/Nexus-Battle-Commerce/security/advisories/new) e incluye:

- Qué parte está afectada y en qué commit.
- Los pasos para reproducirlo.
- El impacto que tendría.

No adjuntes contraseñas, tokens ni datos de otras personas.

## Particularidades de este repositorio

- **El pago es simulado.** No hay pasarela real ni se cobra nada. Los datos de tarjeta llegan en la petición, no se guardan y la respuesta solo devuelve el número enmascarado. Integrar un cobro real exige una revisión de cumplimiento aparte.
- Los importes se modelan como objetos de valor con cantidad entera en la unidad mínima de la moneda: ningún importe se calcula con aritmética de punto flotante.
- Un pedido no puede modificarse una vez confirmado. La regla vive en el agregado y protege la integridad del histórico.
- El cliente se identifica con el identificador de cuenta que proviene del contexto Account; este servicio no almacena correos ni nombres.
- La validación de entrada descarta propiedades no declaradas y rechaza la petición si llegan campos desconocidos, de modo que un cliente no puede fijar el total de su propio pedido.
- La documentación interactiva OpenAPI permanece deshabilitada en producción salvo decisión explícita.

## Identidad y secretos

- En desarrollo el servicio puede arrancar sin autenticación (`AUTH_MODE=disabled`) para que sea fácil probarlo. **En producción se niega a arrancar así**: exige verificar cada token contra Amazon Cognito.
- La configuración sensible llega por variables de entorno. `.env` está ignorado por Git y los archivos de ejemplo no contienen valores reales.
- Ninguna evidencia, registro o captura debe incluir contraseñas ni tokens.

---

---

# 🇺🇸 English

Only `main` receives fixes, on a best-effort basis: this is a finished academic project.

**Please do not open a public issue for a vulnerability.** Use GitHub's [private report](https://github.com/Dabji/Nexus-Battle-Commerce/security/advisories/new) with the affected component and commit, the steps to reproduce it and its impact. Do not attach passwords, tokens or other people's data.
