# Celestial Bodies Database 🌌

Base de datos relacional hecha en PostgreSQL que guarda información sobre galaxias, estrellas, planetas y lunas.

## Estructura

La base de datos `universe` tiene 5 tablas: `galaxy`, `star`, `planet`, `moon` y `constellation`, organizadas de la siguiente forma:

| Tabla           | Llave primaria     | Llave foránea | Relación                  |
|-----------------|--------------------|---------------|---------------------------|
| `galaxy`        | `galaxy_id`        | -             | Contiene muchas estrellas |
| `star`          | `star_id`          | `galaxy_id`   | Pertenece a una galaxia   |
| `planet`        | `planet_id`        | `star_id`     | Orbita una estrella       |
| `moon`          | `moon_id`          | `planet_id`   | Orbita un planeta         |
| `constellation` | `constellation_id` | -             | Independiente             |

## Incluye

- Llaves primarias incrementales de tipo `SERIAL` con el formato `tabla_id`.
- Llaves foráneas que conectan las tablas.
- Restricciones `UNIQUE` y `NOT NULL`.
- Tipos de dato usados: `INT`, `VARCHAR`, `BOOLEAN`, `TEXT` y `NUMERIC`.
- Datos de ejemplo: 6 galaxias, 6 estrellas, 12 planetas, 20 lunas y 5 constelaciones.

## Cómo usarlo

Primero necesitas tener PostgreSQL instalado. Luego, en la terminal, reconstruye la base de datos:

```bash
psql -U postgres < universe.sql
```

Después conéctate y explora:

```sql
\c universe
\d
SELECT * FROM planet;
```

## ¿Qué aprendí con este proyecto?

- Cómo funcionan las llaves foráneas.
- Crear tablas e insertar datos.
- Comandos para visualizar las tablas y su información.
- Usar `JOIN` para unir tablas aunque al principio me costo.
- Estructurar y trabajar de manera ordenada.

Aclarar que lo que me costo al principio fueron las llaves foráneas, editar los datos de la tabla y JOIN. 

## Herramientas usadas

PostgreSQL, SQL, Bash y GitHub Codespaces.
