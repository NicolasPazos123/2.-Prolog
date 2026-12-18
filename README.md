# Juego de rol en Prolog

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

## Capturas / Demo

![Consultas en SWI-Prolog](docs/screenshots/main.svg)

> Demo: consultas reales ejecutadas en SWI-Prolog (captura de arriba)

## Funcionalidad

- [x] Base de conocimiento de personajes, misiones, inventarios y armas. [Commit](https://github.com/NicolasPazos123/2.-Prolog/commit/43c77d41fbe942b98c27d2b455dd1e263800506b)
- [x] Reglas recursivas: factorial, XP acumulada y daño acumulado. [Commit](https://github.com/NicolasPazos123/2.-Prolog/commit/02e3cbaeeee7216b13ab6cc1e0bbb43b5c893e6f)
- [x] Comparaciones entre personajes (mismo nivel, más fuerte, objeto en común). [Commit](https://github.com/NicolasPazos123/2.-Prolog/commit/02e3cbaeeee7216b13ab6cc1e0bbb43b5c893e6f)
- [x] Validar misiones, fusionar inventarios con append/3 y generar un reporte narrativo. [Commit](https://github.com/NicolasPazos123/2.-Prolog/commit/32aa348a8692184119242dd0baf430d5ad4711d8)

## Tecnologías

`Prolog` | `SWI-Prolog` | `Git`

## Ejecución

```bash
git clone https://github.com/NicolasPazos123/2.-Prolog.git
cd 2.-Prolog
swipl juego.pl
?- generar_reporte('Rin', m3, M).
```

## Métricas de Progreso

| Indicador | Valor |
|---|---|
| Commits totales | 5 |
| Issues/PRs fusionados | 0/0 |
| Cobertura de pruebas | No aplica (sin pruebas automatizadas) |
| Última actualización | 2026-12-17 |

## Reflexión y Aprendizajes

- **Habilidades desarrolladas:** pensar en hechos y reglas en lugar de pasos; escribir recursión con caso base y caso recursivo.
- **Qué funcionó bien:** construir el juego en tres entregas (hechos, reglas recursivas y reporte) permitió probar cada parte con consultas antes de seguir.
- **Qué se podría mejorar:** el comentario de `xp_acumulada` dice `30 + N` pero el código calcula `30 * N`; hay que corregirlo, porque un comentario desactualizado confunde más que no tener ninguno. También guardar el archivo en UTF-8 para que SWI-Prolog no avise de caracteres inválidos.
- **Conceptos clave aplicados de la materia:** paradigma lógico, unificación, backtracking, recursión y listas (member/2, append/3).
