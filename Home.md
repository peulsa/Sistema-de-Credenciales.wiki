# 🚀 Sistema de Credenciales para Eventos - Evaluación
## 🧩 Implementación de Prototype
### 🧬 Clonación Profunda (Deep Copy)
```java
// Credencial.java - Implementación perfecta
@Override
public Credencial clone() {
    try {
        Credencial clon = (Credencial) super.clone();
        clon.nombre = new String(this.nombre); // Deep copy explícito
        return clon;
    } catch (CloneNotSupportedException e) {
        throw new RuntimeException("Error en clonación");
    }
}
```
## 🧩 Implementación de Singleton 
### 🌍 Instancia Global Única
```java
// ConfigEvento.java - Patrón perfecto
private static ConfigEvento instancia;

public static ConfigEvento getInstancia() {
    if (instancia == null) {
        instancia = new ConfigEvento(); // Lazy Loading
    }
    return instancia;
}
```
## 🧩 Menú de Consola
### 📋 Funcionalidades implementadas
```java
while (opcion != 3) {
    System.out.println("\n--- MENÚ ---");
    System.out.println("1. Agregar credencial");
    System.out.println("2. Ver credenciales"); 
    System.out.println("3. Salir");
    // ... lógica de control
}
```

**Validaciones destacadas:**
- 🆔 Algoritmo de validación de RUT chileno
- 🧹 Sistema de limpieza de consola
- 🔄 Flujo intuitivo

---

## 📊 Diagrama UML
```mermaid
classDiagram
    class DemonEvento {
        +main(String[] args)  : void
        -scanner : Scanner
        -credenciales : List<Credencial>
        -waiting() : void
        -limpiarConsola() : void
        -validarRutChileno(rut: String) : boolean
    }

     class ConfigEvento {
        -static ConfigEvento instancia   : Instancia única de la clase (Patrón Singleton)
        -String nombreEvento             : Nombre del evento
        -ConfigEvento()                  : Constructor privado para evitar instanciaciones externas
    }

    class Credencial {
        -String nombre
        -String cargo
        -String rut
        +Credencial(nombre: String, cargo: String, rut: String)
        +setNombre(nombre: String) : void
        +setCargo(cargo: String) : void
        +setRut(rut: String) : void
        +mostrar() : void
        +clone() : Credencial
    }

    DemonEvento --> ConfigEvento : Usa
    DemonEvento --> Credencial : Crea y Clona
    Credencial ..|> Cloneable : Implementa


```
---

## 🌟Sistema Funcionando
### Inicio
![image](https://github.com/user-attachments/assets/7e08c598-f951-40ad-8c92-f8bd6329abb6)
### Creación
![image](https://github.com/user-attachments/assets/31f81379-8911-44bd-aa36-f4291061c14d)
### Visualiza la lista de credenciales
![image](https://github.com/user-attachments/assets/f6c1ff4d-bc56-45aa-a6a3-4b8230a39d66)
### Gestionar Lista
![image](https://github.com/user-attachments/assets/6b7a498e-e65e-4a22-b35d-e7b62c9483c6)
![image](https://github.com/user-attachments/assets/9f58c6cf-b4ba-4a78-b020-a78198fa1685)
