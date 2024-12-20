# ProyectoIntegrador_PFR
Repositorio del proyecto integrador - Programación funcional y reactica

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



---

## Análisis de columnas tipo texto

**Distribución de frecuencias**:

- `original_language`: Idiomas más comunes.
- `status`: Estados más frecuentes de las películas.
- `genres`: Géneros más frecuentes (extraídos de JSON).

---

## Trabajo con JSON

**Play-JSON en Scala**:

## Trabajo con JSON

### **Play-JSON en Scala**

#### Ejemplo práctico:

El siguiente código muestra cómo manejar un JSON pequeño con Play-JSON en Scala.

```scala
import play.api.libs.json._

// Clase sencilla para representar los datos del JSON
case class Marker(latitude: Double, longitude: Double, city: String, description: String)

object Marker {
  // Definir cómo se convierte el JSON en objetos Marker
  implicit val markerFormat: Format[Marker] = Json.format[Marker]
}

object SimpleJsonExample {
  def main(args: Array[String]): Unit = {
    // JSON de ejemplo
    val jsonString: String =
      """
      {
        "marcadores": [
          {
            "latitude": 40.416875,
            "longitude": -3.703308,
            "city": "Madrid",
            "description": "Puerta del Sol"
          },
          {
            "latitude": 40.417438,
            "longitude": -3.693363,
            "city": "Madrid",
            "description": "Paseo del Prado"
          },
          {
            "latitude": 40.407015,
            "longitude": -3.691163,
            "city": "Madrid",
            "description": "Estación de Atocha"
          }
        ]
      }
      """

    // Parsear el JSON
    val json = Json.parse(jsonString)

    // Obtener el array de "marcadores"
    val markersJson = (json \"marcadores\").get

    // Convertir el JSON en una lista de objetos Marker
    val markers = markersJson.as[List[Marker]]

    // Imprimir la información de cada marcador
    for (marker <- markers) {
      println("Ciudad: " + marker.city)
      println("Latitud: " + marker.latitude)
      println("Longitud: " + marker.longitude)
      println("Descripción: " + marker.description)
      println()
    }
  }
}
