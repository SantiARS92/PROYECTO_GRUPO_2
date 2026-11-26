# AcompañaMe

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

Aplicación Android para conectar personas con enfermedades o condiciones similares,
facilitando el apoyo mutuo y el intercambio de experiencias. Pensada como un espacio
seguro y confidencial donde los usuarios pueden encontrar a otras personas que
comprenden su situación, como complemento —no sustituto— a la atención médica
profesional.

## Concepto

AcompañaMe no es una red social al uso. Su foco está en el apoyo entre iguales:
cada usuario puede exponer su caso, filtrar personas con condiciones similares y
establecer contacto con quien comparte su situación.

La propuesta incluía:
- Registro y autenticación con perfil y alias de usuario
- Sistema de filtros por enfermedad o condición para encontrar personas cercanas
- Publicación de casos para recibir contacto de otros usuarios con situaciones similares
- Mensajería entre usuarios
- Verificación de usuarios mediante centros hospitalarios (funcionalidad planteada)

## Tecnologías utilizadas

- Java — desarrollo nativo Android
- Android Studio — entorno de desarrollo
- Gradle — gestión del proyecto y dependencias
- PHP — API REST de comunicación con el backend
- MySQL — base de datos relacional (gestionada con phpMyAdmin / XAMPP)
- Volley — cliente HTTP para peticiones a la API
- JSON — formato de intercambio de datos

## Arquitectura

La app sigue una arquitectura cliente–servidor:
- **Cliente Android (Java):** interfaz de usuario y peticiones HTTP a la API.
- **Backend PHP:** controladores REST que gestionan la lógica de negocio.
- **Base de datos MySQL:** almacenamiento y recuperación de información.

## Contexto

Proyecto académico grupal desarrollado durante el ciclo formativo DAM (IFP, 2026).
Equipo de 4 personas. Mi contribución se centró en la parte técnica y de testing,
diseño adaptativo y desarrollo de funcionalidades de la app.
