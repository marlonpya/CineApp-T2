# Cine App · simulacro de la T2 (proyecto base)

[![Compilar](https://github.com/marlonpya/CineApp-T2/actions/workflows/compilar.yml/badge.svg?branch=t2-init)](https://github.com/marlonpya/CineApp-T2/actions/workflows/compilar.yml?query=branch%3At2-init)

Simulacro de la **T2** de *Desarrollo de Aplicaciones Móviles II* (CIBERTEC). Tiene **la misma estructura, pantallas y rúbrica** que el examen: practícalo y úsalo como guía.

| Rama | Contenido |
|---|---|
| **`t2-init`** (esta) | Proyecto base: el punto de partida, igual al que recibirás en el examen |
| [`t2`](https://github.com/marlonpya/CineApp-T2/tree/t2) | Solución resuelta + `SUSTENTACION.md` con las preguntas orales |
| [CineApp (T1)](https://github.com/marlonpya/CineApp) | Simulacro de la T1, en otro repositorio |

## Cómo usar este simulacro
1. Descarga esta rama (**Code → Download ZIP**) y abre `CineApp.xcodeproj` con **Xcode 16 o posterior**.
2. Ejecuta con **⌘R** en un simulador con **iOS 17 o superior**: verás la pantalla de inicio del proyecto base.
3. Con el enunciado y la rúbrica de Blackboard, intenta resolver cada pregunta (P01 a P05) antes de mirar la solución.
4. Compara con la rama [`t2`](https://github.com/marlonpya/CineApp-T2/tree/t2): cada parte de la solución indica a qué pregunta corresponde.
5. Practica la sustentación con `SUSTENTACION.md`: en el examen cada integrante defiende una pregunta sorteada.

> En el examen podrás consultar este simulacro resuelto, las presentaciones y la documentación de Apple. **No se permite IA.**

## Ya está listo (no lo modifiques)
- `Models/Movie.swift`: `struct Movie` y `enum Category`.
- `Data/SampleMovies.swift`: las 12 películas de ejemplo.
- `Services/MovieService.swift`: `fetchMovies(simulateError:)`, tarda 2 segundos.

Crea tus archivos en `Models`, `ViewModels` y `Views`. Código en **inglés**; textos de la interfaz en **español**.
