# Unidad 2 · Intercarreras UNL 2026

Modelo relacional y base de datos del sistema de gestión del torneo **Intercarreras UNL 2026**
(inscripciones por carrera, disciplinas y categorías, torneos, partidos, pruebas, árbitros, sanciones, resultados y presupuesto).

## Información general

| | |
|---|---|
| **Facultad** | FEIRNNET |
| **Carrera** | Computación |
| **Ciclo / paralelo** | Ciclo 3-A |
| **Periodo académico** | Septiembre 2026 - Marzo 2027 |
| **Materia** | Base de datos |
| **Docente** | Rene Guaman |
| **Estudiante** | Christopher Alexander Pineda Rodas |

## Contenido

| Elemento | Archivo |
|---|---|
| Modelo relacional (diagrama) | [diagramas/modelo_relacional_intercarreras.png](diagramas/modelo_relacional_intercarreras.png) |
| Base de datos SQLite | [base_de_datos/intercarreras_unl_2026.db](base_de_datos/intercarreras_unl_2026.db) |
| Script SQL (esquema + datos) | [sql/intercarreras_unl_2026.sql](sql/intercarreras_unl_2026.sql) |

## Modelo relacional

![Modelo relacional Intercarreras UNL 2026](diagramas/modelo_relacional_intercarreras.png)

Agrupación de tablas (por colores en el diagrama):

- **Catálogos:** `FACULTAD`, `CARRERA`, `JUGADOR`
- **Competencia:** `COMPETENCIA`, `DISCIPLINA`, `ESCENARIO`, `DISCIPLINA_CATEGORIA`, `PRUEBA`
- **Inscripción:** `HOJA_INSCRIPCION`, `INSCRIPCION_CATEGORIA`, `JUGADOR_INSCRIPCION`
- **Juego:** `TORNEO`, `PARTIDO`, `ARBITRO`, `SANCION`
- **Resultados:** `RESULTADO_FINAL`, `RESULTADO_PRUEBA`
- **Dinero:** `PAGO`, `PRESUPUESTO`

Además incluye 4 triggers (`trg_sumar_jugador_equipo`, `trg_restar_jugador_equipo`, `trg_mayusculas_jugador_insert`, `trg_mayusculas_jugador_update`) y 2 vistas (`v_equipos_inscritos`, `v_posiciones_torneo`).

## Cómo usar la base de datos

Requisito: **SQLite 3** (la base se creó con la versión 3.45).

Abrir el archivo `.db` directamente:

```bash
sqlite3 base_de_datos/intercarreras_unl_2026.db
```

O crearla desde el script:

```bash
sqlite3 nueva.db < sql/intercarreras_unl_2026.sql
```

Comprobar el resultado:

```sql
.tables
SELECT * FROM v_posiciones_torneo;
```

---

Christopher Alexander Pineda Rodas
