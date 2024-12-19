# Dataset Analysis

## Tablas de datos

| Columna                | Tipo de Dato | Propósito                                                  | Observaciones                                      |
|------------------------|--------------|-----------------------------------------------------------|---------------------------------------------------|
| adult                 | Booleano     | Indica si la película está clasificada como solo para adultos | Sin valores nulos                                  |
| belongs_to_collection | Object       | Información sobre la colección a la que pertenece la película | Contiene JSON anidado                              |
| budget                | Entero       | Presupuesto de la película en dólares                     | Valores pueden incluir ceros                       |
| genres                | Object       | Géneros asociados a la película                           | Contiene JSON anidado                              |
| homepage              | Object       | URL del sitio oficial de la película                      | Puede estar vacío                                  |
| id                    | Entero       | Identificador único de la película                        | Sin valores duplicados                             |
| imdb_id               | String       | Identificador único en IMDb                               | Sigue un formato estándar ("tt1234567")           |
| original_language     | String       | Idioma original de la película                            | Generalmente códigos de idioma ISO                |
| original_title        | String       | Título original de la película                            | Sin valores nulos                                  |
| overview              | String       | Resumen de la película                                    | Puede estar vacío                                  |
| popularity            | Flotante     | Métrica de popularidad                                    | Valores pueden variar ampliamente                  |
| poster_path           | String       | Ruta relativa al póster de la película                    | Puede estar vacío                                  |
| production_companies  | Object       | Compañías productoras asociadas                          | Contiene JSON anidado                              |
| production_countries  | Object       | Países donde se produjo la película                      | Contiene JSON anidado                              |
| release_date          | String       | Fecha de lanzamiento                                      | Formato "YYYY-MM-DD"                              |
| revenue               | Entero       | Ingresos generados por la película en dólares            | Valores pueden incluir ceros                       |
| runtime               | Entero       | Duración de la película en minutos                       | Puede contener valores nulos                       |
| spoken_languages      | Object       | Idiomas hablados en la película                          | Contiene JSON anidado                              |
| status                | String       | Estado de la película (ej. "Released", "Post Production") | Sin valores nulos                                  |
| tagline               | String       | Eslogan de la película                                    | Puede estar vacío                                  |
| title                 | String       | Título principal de la película                          | Sin valores nulos                                  |
| video                 | Booleano     | Indica si hay un video asociado                          | Sin valores nulos                                  |
| vote_average          | Flotante     | Promedio de calificaciones                               | Valores entre 0 y 10                               |
| vote_count            | Entero       | Cantidad de calificaciones                               | Sin valores nulos                                  |
| keywords              | Object       | Palabras clave asociadas                                 | Contiene JSON anidado                              |
| cast                  | Object       | Reparto principal de la película                        | Contiene JSON anidado                              |
| crew                  | Object       | Equipo técnico de la película                           | Contiene JSON anidado                              |
| ratings               | Object       | Reseñas y puntuaciones de usuarios                      | Contiene JSON anidado                              |

---

## Análisis de columnas numéricas

**Estadísticas básicas**:

| Columna       | Mínimo | Máximo        | Promedio      | Mediana | Desviación Estándar |
|---------------|--------|---------------|---------------|---------|----------------------|
| budget        | 0.00   | 130,000,000.00 | 3,624,897.96  | 0.00    | 18,911,852.46       |
| popularity    | 0.00   | 26.88         | 2.41          | 0.57    | 5.05                |
| revenue       | 0.00   | 847,423,452.00 | 16,794,864.01 | 0.00    | 101,144,172.41      |
| runtime       | 0.00   | 360.00        | 99.13         | 98.00   | 44.16               |
| vote_average  | 0.00   | 9.50          | 5.43          | 6.00    | 2.40                |
| vote_count    | 0.00   | 6,656.00      | 260.37        | 4.00    | 1,045.22            |

---

## Análisis de columnas tipo texto

**Distribución de frecuencias**:

- `original_language`: Idiomas más comunes.
- `status`: Estados más frecuentes de las películas.
- `genres`: Géneros más frecuentes (extraídos de JSON).

---

## Trabajo con JSON

**Play-JSON en Scala**:

1. **Introducción**: Play-JSON es una biblioteca para manejar estructuras JSON en Scala.
2. **Ejemplo básico**:
   ```scala
   import play.api.libs.json._

   val jsonString = """{"name": "Inception", "year": 2010}"""
   val json = Json.parse(jsonString)

   val name = (json \ "name").as[String]
   println(name) // "Inception"
   ```
3. **Uso práctico en este dataset**:
   - Parsear columnas como `genres` o `ratings` para extraer información relevante (por ejemplo, géneros principales o puntuaciones promedio).

