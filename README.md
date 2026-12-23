```text
+--------------------------------------------------------------+
|                                                              |
|     +---------+    ___   _ _____ _____ ___ ___ _  _ ___      |
|     | Pattern |   | _ \ /_\_   _|_   _| __| _ \ \| / __|     |
|     +---------+   |  _// _ \| |   | | | _||   / .` \__ \     |
|     | +exec() |   |_| /_/ \_\_|   |_| |___|_|_\_|\_|___/     |
|     +---------+                                              |
|                                                              |
|      > Ejemplos practicos de patrones de diseno en Java      |
|                                                              |
+--------------------------------------------------------------+
```

---

## Qué es

Colección autocontenida de ejemplos en Java y apuntes teóricos ([APUNTES.md](APUNTES.md)) pensados como referencia rápida y práctica para los principales **patrones de diseño GoF** (creacionales, estructurales y de comportamiento).

```text
ds-patterns_examples/
|-- APUNTES.md             # Resumen teorico y diagramas UML en Mermaid
|-- Factories/
|   |-- AbstractFactory/   # Familia de componentes GUI (Windows / Web)
|   +-- FactoryMethod/     # Dialogos y botones segun plataforma
|-- Prototype/             # Clonado de figuras geometricas
|-- Singleton/             # Logger de instancia unica
|-- Adapter/
|   |-- Clases/            # Adapter de clases (reproductor multimedia)
|   +-- Objetos/           # Adapter de objetos (reproductor multimedia)
|-- Composite/             # Sistema de ficheros y directorios
|-- Decorator/             # Armadura modular por zonas sobre criaturas
|-- Command/               # Mando a distancia (luces y ventilador)
|-- Observer/              # Canal de YouTube y suscriptores
|-- State/                 # Maquina expendedora con estados
|-- Strategy/              # Estrategias de descuento en pedidos
|-- TemplateMethod/        # Preparacion de bebidas calientes (cafe / te)
+-- Visitor/               # Impresion y conteo de paginas de un libro
```

---

## Tecnologías

![Java](https://img.shields.io/badge/Java-JDK-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-GoF%20Patterns-2B5B84?style=flat-square)
![Mermaid](https://img.shields.io/badge/UML-Mermaid-FF3670?style=flat-square&logo=mermaid&logoColor=white)
![Stdlib](https://img.shields.io/badge/Dependencias-Ninguna-2ea44f?style=flat-square)

---

## Cómo probarlo

Cada carpeta es independiente y no requiere dependencias externas (solo **JDK 11 o superior**). Para compilar y ejecutar cualquier ejemplo:

```bash
git clone https://github.com/DiegoLangreo7/ds-patterns_examples.git
cd ds-patterns_examples

# Ejemplo con Strategy (sustituye la carpeta por cualquier patron)
javac -encoding UTF-8 -d bin Strategy/*.java
java -cp bin Main
```

> En el patrón `Visitor`, la clase principal se llama `Client` (`java -cp bin Client`).

---

## Bibliografía

- [Refactoring.Guru — Patrones de diseño](https://refactoring.guru/es/design-patterns/)
- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.

---

## Autor

- **Diego García González** ([@DiegoLangreo7](https://github.com/DiegoLangreo7))
