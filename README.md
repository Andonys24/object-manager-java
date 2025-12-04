# Object Manager

Administrador de objetos con persistencia desarrollado en Java que permite crear, gestionar y serializar objetos de diferentes tipos mediante una interfaz de consola interactiva.

## 📋 Descripción

Object Manager es una aplicación educativa que implementa un sistema de gestión de objetos con capacidades de serialización y deserialización. Permite trabajar con múltiples tipos de objetos (Persona, Vehículo, Punto Geográfico) y persiste los datos en archivos binarios.

### Características Principales

- ✅ **Gestión CRUD**: Crear, leer, actualizar y eliminar objetos
- ✅ **Serialización de Objetos**: Persistencia de datos en archivos binarios
- ✅ **Múltiples Tipos**: Soporte para Persona, Vehículo y Punto Geográfico
- ✅ **Validación de Datos**: Entrada validada y formateo de información
- ✅ **Sistema de Logging**: Registro de operaciones en consola y archivo
- ✅ **Interfaz Menú**: Navegación intuitiva por línea de comandos

## 🚀 Inicio Rápido

### Requisitos

- **Java**: JDK 11+
- **Maven**: 3.6+

### Compilación

```bash
# Clonar el repositorio
git clone https://github.com/Andonys24/object-manager.git
cd object-manager

# Compilar con Maven
mvn clean compile
```

### Ejecución

```bash
mvn exec:java -Dexec.mainClass="edu.is210.Main"
```

## 💡 Uso

### Operaciones Disponibles

1. **Crear Persona**: Añade un nuevo contacto con nombre, edad y email
2. **Crear Vehículo**: Registra un vehículo con marca, modelo y año
3. **Crear Punto Geográfico**: Define una ubicación con latitud y longitud
4. **Listar Objetos**: Visualiza todos los objetos almacenados
5. **Guardar**: Persiste los datos en archivo serializado
6. **Cargar**: Recupera objetos previamente guardados
7. **Salir**: Cierra la aplicación

### Ejemplo de Flujo

```
Menu Principal
> Crear Persona
> Ingrese nombre: Juan
> Ingrese edad: 25
> Ingrese email: juan@example.com
> Persona guardada exitosamente
> Listar Objetos
> [Persona] Juan - 25 años - juan@example.com
> Salir
```

## 🔧 Configuración

Los datos se persisten automáticamente en el archivo `objetos.dat` ubicado en el directorio raíz del proyecto.

```java
String DATA_FILE = "objetos.dat";  // Archivo de persistencia
```

## 📚 Concepto Educativo

Este proyecto enseña:

- **Serialización en Java**: Implementación de `Serializable` para persistencia
- **I/O de Objetos**: Uso de `ObjectInputStream` y `ObjectOutputStream`
- **Programación Orientada a Objetos**: Jerarquía de clases y polimorfismo
- **Validación de Datos**: Control de entrada del usuario
- **Manejo de Excepciones**: Gestión de errores de I/O y formato
- **Logging**: Registro de operaciones y eventos

### Clases Principales

#### [`edu.is210.Main`](src/main/java/edu/is210/Main.java)
Punto de entrada que gestiona el menú principal y flujo de la aplicación.

#### [`edu.is210.classes.Objetos`](src/main/java/edu/is210/classes/Objetos.java)
Clase base abstracta que define la interfaz común para todos los objetos gestionables.

#### [`edu.is210.classes.Persona`](src/main/java/edu/is210/classes/Persona.java)
Clase que representa una persona con nombre, edad y email. Implementa serialización.

#### [`edu.is210.classes.Vehiculo`](src/main/java/edu/is210/classes/Vehiculo.java)
Clase que representa un vehículo con marca, modelo y año de fabricación.

#### [`edu.is210.classes.PuntoGeografico`](src/main/java/edu/is210/classes/PuntoGeografico.java)
Clase que almacena coordenadas geográficas (latitud y longitud).

#### [`edu.is210.includes.Serializer`](src/main/java/edu/is210/includes/Serializer.java)
Utilidad centralizada para guardar y cargar objetos desde archivos binarios.

#### [`edu.is210.includes.Utilidades`](src/main/java/edu/is210/includes/Utilidades.java)
Funciones de apoyo: validación de entrada, formateo y mensajes de usuario.

## 🔗 Repositorio Principal

- [Java Core Concepts](https://github.com/Andonys24/java-core-concepts.git): índice con referencias a todos los módulos y proyectos de la serie.

## 🤝 Contribuciones

Las mejoras y sugerencias son bienvenidas.

## 📄 Licencia

Este proyecto es de uso educativo.

## 👨‍💻 Autor

**Andoni Hernández** - [@Andonys24](https://github.com/Andonys24)

---

**Última actualización**: 2025  
**Estado**: Completado y documentado