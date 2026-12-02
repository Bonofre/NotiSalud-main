# 🏥 NotiSalud

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&logoColor=white)
![Room](https://img.shields.io/badge/Room-SQLite-3DDC84?logo=android&logoColor=white)
![Android](https://img.shields.io/badge/Android_7.0+-3DDC84?logo=android&logoColor=white)

App Android para **pre-registrar una consulta de urgencia** desde el celular: el paciente describe sus síntomas antes de llegar y el personal de enfermería revisa y valida la información.

---

## 🎯 El problema

En la urgencia, buena parte de la espera se va en el registro inicial: qué le pasa al paciente, hace cuánto tiempo y si tiene alergias. Si el paciente lo informa desde su celular, enfermería recibe los datos ordenados y puede priorizar antes.

## ✨ Funcionalidades

| Rol | Qué puede hacer |
|---|---|
| **Paciente** | Iniciar sesión con su RUN y describir su problema de salud, los días con fiebre y sus alergias. |
| **Enfermería** | Ver la lista de pacientes, revisar el detalle de cada uno y **validar o anular** la solicitud. |

Inicio de sesión y registro de usuarios con **RUN, nombre y tipo de usuario**, guardados localmente en el dispositivo.

## 🏗️ Arquitectura (MVVM)

```mermaid
flowchart LR
    UI[Pantallas<br/>Jetpack Compose] --> VM[UsuariosViewModel]
    VM --> R[UsuariosRepository]
    R --> DAO[UsuariosDao]
    DAO --> DB[(Room · SQLite)]
```

- **UI declarativa** con Jetpack Compose y Material 3.
- **MVVM**: las pantallas no acceden a la base de datos; lo hacen a través del ViewModel y el repositorio.
- **Room** para la persistencia local, con consultas tipadas en el DAO.

## 🚀 Ejecutarlo

1. Abrir el proyecto en **Android Studio**.
2. Esperar la sincronización de Gradle.
3. Ejecutar en un emulador o dispositivo con **Android 7.0 (API 24)** o superior.

## 🔭 Mejoras pendientes

- Guardar las contraseñas con hash en lugar de texto plano.
- Sincronizar los datos con un servidor para que enfermería los reciba en tiempo real.

---
Proyecto académico · Desarrollado por **Brayan Onofre Calle** · [Portafolio](https://bonofreproyectos.cl)
