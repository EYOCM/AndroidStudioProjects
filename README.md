 App de Notas – Compose + MVVM

Estudiante: Elmer Yoc  
Curso: Programación 2  
Universidad: UMG

---

 Descripción
Aplicación móvil en Android que permite crear, listar y eliminar notas utilizando Jetpack Compose y la arquitectura MVVM.

---

Tecnologías usadas
- Kotlin
- Android Studio
- Jetpack Compose
- ViewModel + StateFlow (MVVM)
- Material3

---

Cómo ejecutar
1. Clonar o descargar este repositorio.
2. Abrir en Android Studio.
3. Ejecutar en un emulador Android (API 24+) o dispositivo físico.

---

Arquitectura MVVM
- Model: `Note.kt`
- ViewModel: `NoteViewModel.kt`
- View (UI): `MainScreen.kt` y `MainActivity.kt`


Errores comunes y soluciones
Unresolved reference 'MainScreen'** → Verificar que el `package` en `MainScreen.kt` sea `...ui`.
Paquete con mayúscula Cambiar `ActividadSemanal10` a `actividadsemanal10` (minúsculas).