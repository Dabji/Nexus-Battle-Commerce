# 🎓 Aprende con Commerce / Learn with Commerce

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Commerce** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo completar una compra que toca tres servicios sin una transacción que los una?

## Paso 1: Dibujar los estados antes de programar

Cada compra está siempre en un estado conocido. Si el proceso se cae, al volver sabe por dónde seguir.

> **Aprendizaje clave:** si no puedes nombrar el estado intermedio, no podrás recuperarte de él.

## Paso 2: Compensar en lugar de deshacer

No existe un «deshacer» entre servicios. Si la entrega se rechaza, se devuelve la reserva con otra operación.

> **Aprendizaje clave:** en una saga, volver atrás también es avanzar.

## Paso 3: Espaciar los reintentos

Un fallo pasajero se resuelve en segundos. Uno permanente, repetido sin pausa, solo hace ruido y gasta recursos.

> **Aprendizaje clave:** reintentar sin espera ni límite es otro error, no una solución.

## 🧪 Ejercicios

1. Sigue una compra en `docs/architecture.md` y anota qué pasa si el servicio se apaga después de «Entregado».
2. Calcula cuántos intentos hace en 10 minutos un correo que nunca se entrega, con y sin espera creciente.
3. Escribe una prueba que cambie el precio del catálogo y compruebe que el pedido no cambia.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Commerce** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you complete a purchase across three services without a shared transaction?

## Step 1: Draw the states before coding

Every purchase is always in a known state. If the process dies, it knows where to continue.

> **Key takeaway:** if you cannot name the state in the middle, you cannot recover from it.

## Step 2: Compensate instead of rolling back

There is no undo across services. If delivery is refused, the reservation is returned with another operation.

> **Key takeaway:** in a saga, going back is also a step forward.

## Step 3: Space out the retries

A temporary failure clears in seconds. A permanent one, repeated without a pause, is only noise and cost.

> **Key takeaway:** retrying with no wait and no limit is another bug, not a fix.

## 🧪 Exercises

1. Follow a purchase in `docs/architecture.md` and note what happens if the service stops after "Delivered".
2. Work out how many attempts an undeliverable email makes in 10 minutes, with and without backoff.
3. Write a test that changes the catalog price and checks that the order does not change.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
