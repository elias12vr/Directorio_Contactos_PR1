<div align="center">

# 📇 Directorio de Contactos

**Aplicación Android para gestionar contactos separados por usuario.**

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Picasso](https://img.shields.io/badge/Picasso-2.8-1E88E5?style=flat-square)

</div>

Directorio de contactos desarrollado en **Kotlin** para Android. Cada persona registrada inicia sesión con su usuario y solo puede ver y modificar **sus propios contactos**, que se guardan en una base de datos **SQLite** local.

## ✨ Características

- Registro de usuarios con nombre, usuario y contraseña.
- Inicio de sesión con validación contra SQLite.
- Sesión del usuario activo guardada en `SharedPreferences`.
- Contactos aislados por usuario: cada cuenta ve únicamente su directorio.
- Alta de contactos con nombre, teléfono, correo e imagen opcional.
- Lista de contactos en un diálogo para seleccionar uno.
- Edición y eliminación del contacto seleccionado.
- Selección de foto desde la galería y recorte circular con **Picasso**.
- Avatar por defecto cuando el contacto no tiene imagen.
- Interfaz con Material Components y fondos personalizados.

## 🧱 Stack

- **Kotlin** + **Android SDK**
- **SQLiteOpenHelper** para la persistencia local
- **Picasso** para cargar y recortar imágenes
- **Material Components** y **ConstraintLayout**
- **SharedPreferences** para recordar al usuario activo

## 📱 Requisitos

- Android Studio con soporte para **AGP 8.5.1** (JDK 17).
- Android **7.0 (API 24)** o superior.
- El proyecto compila con `compileSdk 35` y `targetSdk 34`.

## 🚀 Compilación

Desde Android Studio:

1. Abre la carpeta del proyecto.
2. Espera a que Gradle sincronice.
3. Ejecuta la app en un emulador o dispositivo.

Desde la terminal:

```bash
git clone https://github.com/elias12vr/Directorio_Contactos_PR1.git
cd Directorio_Contactos_PR1
./gradlew assembleDebug
```

El APK se genera en `app/build/outputs/apk/debug/app-debug.apk`.

## 🕹️ Uso

1. Pulsa **Registrar** en la pantalla de inicio y crea una cuenta.
2. Inicia sesión con el usuario y la contraseña.
3. En la pantalla principal, toca la imagen para elegir una foto (opcional).
4. Escribe nombre, teléfono y correo, y pulsa **Guardar Contacto**.
5. Pulsa **Mostrar Contactos** para abrir la lista y seleccionar un contacto.
6. Con un contacto seleccionado aparecen los botones **Editar Información** y **Eliminar Contacto**.

## 🗄️ Base de datos

**Tabla `usuarios`**

| Campo | Tipo | Descripción |
| :-- | :-- | :-- |
| `id` | INTEGER PK | Identificador autoincremental. |
| `nombre` | TEXT | Nombre completo. |
| `usuario` | TEXT UNIQUE | Nombre de usuario para iniciar sesión. |
| `contrasena` | TEXT | Contraseña del usuario. |

**Tabla `informacion_contactos`**

| Campo | Tipo | Descripción |
| :-- | :-- | :-- |
| `id` | INTEGER PK | Identificador del contacto. |
| `usuario_id` | INTEGER FK | Usuario propietario del contacto. |
| `nombre` | TEXT | Nombre del contacto. |
| `telefono` | TEXT | Teléfono. |
| `email` | TEXT | Correo electrónico. |
| `imagen_uri` | TEXT | URI de la foto elegida de la galería. |

## 📁 Estructura

```text
app/src/main/java/com/example/directorio_contactos_pr1/
├── MainActivity.kt          # Inicio de sesión
├── Registro_Usuario.kt      # Registro de cuentas
├── Principal.kt             # CRUD de contactos y selección de foto
└── SQLITE_MANAGER.kt        # Creación y versionado de la base de datos
```

## 📝 Notas

- Es un proyecto académico. Las contraseñas se guardan **sin hash** en SQLite; para una app real usa bcrypt/Argon2 y `EncryptedSharedPreferences`.
- No incluye cierre de sesión ni sincronización en la nube.
- Los contactos viven solo en el dispositivo; desinstalar la app borra la base de datos.

---

<div align="center">
  <sub>Hecho por <a href="https://github.com/elias12vr">elias12vr</a></sub>
</div>
