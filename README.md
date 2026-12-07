# DP-2026-Grupo1-Calculadora — Calculadora Modular Extensible con Historial

Proyecto Final del curso **Diseño de Patrones (100000SI47)** — Universidad Tecnológica del Perú (UTP), Periodo 2026 – Ciclo 2 Agosto.

## Integrantes del Grupo

| Apellidos y Nombres | Código UTP | Usuario GitHub | Rol |
| :--- | :--- | :--- | :--- |
| Mendoza Prado, James Lowys | U23316325 | LowysMP | Arquitectura y Modelo SOLID |
| Santiago Lequernaqué Infante | U23323689 | santiagolq | Desarrollo Factory Method |
| Mogollon Moran Reyner Alonso | U24306796 | reynermogollonmoran117-ops | Desarrollo Patrón Adapter |
| Vilela Aguilera Xavier Steve | U24267585 | Vilelaaguilera-beep | Documentación UML y Pruebas |

---

## Descripción del Problema que Resuelve

En una aplicación de cálculo que requiere crecer con nuevas operaciones matemáticas (binarias de 2 operandos y unarias de 1 operando) y mantener un registro auditado de resultados, programar toda la lógica dentro de una sola clase con condicionales `if/else` o `switch` acopla la creación de objetos, duplica código de entrada/salida y dificulta el mantenimiento.

Este sistema resuelve el problema separando responsabilidades mediante principios **SOLID** y aplicando dos patrones de diseño **GoF**: **Factory Method** (para centralizar la instanciación de operaciones) y **Adapter** (para unificar operaciones de un solo número con las operaciones estándar de dos números).

---

## Patrones de Diseño Aplicados (GoF)

| Patrón | Tipo | Problema que resuelve | Clases participantes |
| :--- | :--- | :--- | :--- |
| **Factory Method** | Creacional | Centraliza la creación de operaciones evitando que `Main` instancie directamente clases concretas (`new Suma()`, `new Resta()`, etc.). | `Operacion` *(Product)*, `Suma`, `Resta`, `Multiplicacion`, `Division` *(ConcreteProducts)*, `OperacionFactory` *(Creator)* |
| **Adapter** | Estructural | Permite adaptar la interfaz incompatible `OperacionUnNumero` (1 operando, como `RaizCuadrada`) al contrato `Operacion` (2 operandos). | `Operacion` *(Target)*, `OperacionUnNumero` / `RaizCuadrada` *(Adaptee)*, `AdaptadorOperacionUnaria` *(Adapter)* |

### Ficha Técnica de los Patrones

1. **Factory Method (Creacional):**
   * **Ventajas:** Elimina el acoplamiento entre el cliente (`Main`) y las clases concretas; facilita agregar nuevas operaciones (ej. `Potencia`) creando una clase y registrándola en la fábrica sin modificar `Calculadora`.
   * **Desventajas:** Incrementa ligeramente la cantidad de clases del proyecto por cada operación agregada.
2. **Adapter (Estructural):**
   * **Ventajas:** Permite reutilizar operaciones unarias existentes (`RaizCuadrada`) sin modificar su interfaz (`OperacionUnNumero`) ni duplicar métodos de ejecución en `Calculadora`, cumpliendo ISP y OCP.
   * **Desventajas:** Añade una capa intermedia de delegación por cada familia incompatible adaptada.

### Comparación Antes vs. Después de los Patrones

**Antes (sin patrones — acoplamiento en `Main` y firmas incompatibles):**

```java
if (opcion == 1) {
    Suma s = new Suma();
    resultado = s.calcular(a, b);
} else if (opcion == 5) {
    RaizCuadrada r = new RaizCuadrada();
    resultado = r.calcularUnNumero(a); // Firma distinta de 1 operando
}
```

**Después (con Factory Method + Adapter — desacoplado y polimórfico):**

```java
Operacion op = OperacionFactory.crearOperacion(opcion);
double resultado = calc.calcular(op, a, b);
```

---

## Diagrama de Clases Final (UML)

<img width="1860" height="1080" alt="diagrama-clases" src="https://github.com/user-attachments/assets/1806ac6e-3a19-451f-88d7-396a19274382" />
---

## Estructura del Repositorio

```text
DP-2026-Grupo1-Calculadora/
├── README.md
├── .gitignore
├── docs/
│   ├── diagrama-clases.png
│   ├── presentacion.pdf
│   ├── cap1-menu.png
│   ├── cap2-factory.png
│   ├── cap3-adapter.png
│   └── cap4-historial.png
└── src/
    ├── modelo/
    │   ├── Calculadora.java
    │   ├── Historial.java
    │   └── HistorialLista.java
    ├── patrones/
    │   ├── factory/
    │   │   ├── Operacion.java
    │   │   ├── Suma.java
    │   │   ├── Resta.java
    │   │   ├── Multiplicacion.java
    │   │   ├── Division.java
    │   │   └── OperacionFactory.java
    │   └── adapter/
    │       ├── OperacionUnNumero.java
    │       ├── RaizCuadrada.java
    │       └── AdaptadorOperacionUnaria.java
    └── Main.java
```

---

## Instrucciones para Compilar y Ejecutar

### Requisitos previos

* **Java Development Kit (JDK) 17** o superior.
* Terminal o consola (CMD, PowerShell, Bash o terminal integrada del IDE).

### Pasos desde la raíz del repositorio

1. **Compilar todos los paquetes:**

   ```bash
   javac -d bin src/modelo/*.java src/patrones/factory/*.java src/patrones/adapter/*.java src/Main.java
   ```
2. **Ejecutar la aplicación:**

   ```bash
   java -cp bin Main
   ```

---

## Capturas de Funcionamiento

### 1. Menú Principal (Interfaz de Consola)

<img width="863" height="435" alt="image" src="https://github.com/user-attachments/assets/633d66da-6f0f-4ac6-bec6-1f71cea1b828" />


### 2. Aplicación del Patrón Factory Method (Operaciones Binarias)

<img width="680" height="731" alt="image" src="https://github.com/user-attachments/assets/0eccd9a2-3fc0-41fd-befa-6d4dc19bfad6" />


### 3. Aplicación del Patrón Adapter (Operación Unaria — Raíz Cuadrada)

<img width="939" height="523" alt="image" src="https://github.com/user-attachments/assets/e4198887-7f4c-4ecc-b34a-134f49cd61f2" />


### 4. Consulta de Historial Desacoplado

<img width="938" height="475" alt="image" src="https://github.com/user-attachments/assets/52ee3762-d45c-4988-bed9-e8d63eb60da9" />

## Recomendaciones

- Mantener una estructura modular y organizada del código para facilitar su comprensión y mantenimiento.
- Aplicar correctamente los patrones de diseño Factory Method y Adapter para reducir el acoplamiento y permitir una mejor integración de las operaciones.
- Realizar pruebas para cada operación matemática, incluyendo casos especiales como la división entre cero y la raíz cuadrada de números negativos.
- Continuar aplicando los principios SOLID para facilitar futuras modificaciones y la incorporación de nuevas funcionalidades.
- Mantener actualizada la documentación del proyecto, incluyendo el diagrama UML y las instrucciones de ejecución.
- Utilizar Git y GitHub para registrar los avances, controlar las versiones y facilitar el trabajo colaborativo.

  ## Conclusión

El desarrollo de la calculadora modular extensible permitió aplicar los conceptos de programación orientada a objetos y patrones de diseño en una solución práctica. Mediante Factory Method se organizó la creación de las operaciones matemáticas, mientras que Adapter permitió integrar operaciones unarias con una interfaz diseñada para operaciones de dos parámetros. 

Asimismo, el proyecto permitió comprender la importancia de los principios SOLID, la reutilización de código y la separación de responsabilidades para construir un software más organizado y fácil de mantener.

En conclusión, se logró desarrollar una calculadora con una estructura modular que facilita su mantenimiento y permite incorporar nuevas operaciones en el futuro. Además, el trabajo en equipo y el uso de GitHub fortalecieron nuestras habilidades de desarrollo colaborativo.
