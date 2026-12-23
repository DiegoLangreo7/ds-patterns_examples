# Apuntes de Patrones de Diseño (GoF)

Resumen teórico de referencia para los patrones implementados en este repositorio, con sus diagramas UML en Mermaid y enlace directo al código de ejemplo.

## Índice

- **Creacionales:** [Factory Method](#factory-method) | [Abstract Factory](#abstract-factory) | [Prototype](#prototype) | [Singleton](#singleton)
- **Estructurales:** [Adapter](#adapter) | [Composite](#composite) | [Decorator](#decorator)
- **Comportamiento:** [Command](#command) | [Observer](#observer) | [State](#state) | [Strategy](#strategy) | [Template Method](#template-method) | [Visitor](#visitor)
- [Bibliografía](#bibliografía)

---

## Creacionales

### Factory Method

- **Qué modela:** delega la creación de objetos a una subclase sin que el cliente (el código que usa el objeto) necesite saber qué clase concreta está creando.
- **Por qué:** permite a las subclases decidir qué tipo de objeto instanciar, aportando flexibilidad sin acoplar el cliente a clases concretas.
- **Cuándo usarlo:**
  - Cuando el objeto a crear depende del contexto o de las circunstancias.
  - Cuando el cliente solo trabaja con la interfaz del producto y no debe conocer su clase concreta.
  - Cuando la lógica de creación es compleja o cambia con frecuencia y se quiere desacoplar del cliente.
  - Habitualmente se apoya en un *Template Method* en el `Creator`.
- **Ejemplo:** [Factories/FactoryMethod/](Factories/FactoryMethod/)

```mermaid
classDiagram
    class Product {
        <<interface>>
    }
    class ConcreteProduct
    class Creator {
        <<abstract>>
        +anOperation()
        #factoryMethod()* Product
    }
    class ConcreteCreator {
        #factoryMethod() Product
    }

    Product <|.. ConcreteProduct
    Creator <|-- ConcreteCreator
    ConcreteCreator ..> ConcreteProduct : creates
```

---

### Abstract Factory

- **Qué modela:** permite crear familias de objetos relacionados sin especificar sus clases concretas.
- **Por qué:** garantiza que todos los elementos de una familia se creen de forma consistente y conjunta, evitando mezclar variantes incompatibles.
- **Cuándo usarlo:**
  - Cuando existen múltiples familias de productos que deben instanciarse de forma coherente sin exponer sus clases concretas al cliente.
- **Ejemplo:** [Factories/AbstractFactory/](Factories/AbstractFactory/)

```mermaid
classDiagram
    class Client
    class AbstractFactory {
        <<interface>>
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }
    class ConcreteFactory1 {
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }
    class ConcreteFactory2 {
        +createProductA() AbstractProductA
        +createProductB() AbstractProductB
    }
    class AbstractProductA {
        <<interface>>
    }
    class AbstractProductB {
        <<interface>>
    }
    class ProductA1
    class ProductA2
    class ProductB1
    class ProductB2

    Client --> AbstractFactory
    Client --> AbstractProductA
    Client --> AbstractProductB
    AbstractFactory <|.. ConcreteFactory1
    AbstractFactory <|.. ConcreteFactory2
    AbstractProductA <|.. ProductA1
    AbstractProductA <|.. ProductA2
    AbstractProductB <|.. ProductB1
    AbstractProductB <|.. ProductB2
    ConcreteFactory1 ..> ProductA1 : creates
    ConcreteFactory1 ..> ProductB1 : creates
    ConcreteFactory2 ..> ProductA2 : creates
    ConcreteFactory2 ..> ProductB2 : creates
```

---

### Prototype

- **Qué modela:** permite crear nuevos objetos copiando un prototipo existente en lugar de construirlos desde cero.
- **Por qué:** ofrece una forma eficiente y flexible de duplicar objetos complejos ya configurados sin acoplarse a su clase concreta.
- **Cuándo usarlo:**
  - Cuando instanciar un objeto desde cero es costoso o requiere mucha configuración previa.
  - Cuando se necesitan múltiples objetos con configuraciones muy similares o pequeñas variantes respecto a una base común.
- **Ejemplo:** [Prototype/](Prototype/)

```mermaid
classDiagram
    class Client {
        -prototype: Prototype
        +operation()
    }
    class Prototype {
        <<interface>>
        +clone() Prototype
    }
    class ConcretePrototype1 {
        +clone() Prototype
    }
    class ConcretePrototype2 {
        +clone() Prototype
    }

    Client --> Prototype
    Prototype <|.. ConcretePrototype1
    Prototype <|.. ConcretePrototype2
```

---

### Singleton

- **Qué modela:** restringe la instanciación de una clase a un único objeto y proporciona un punto de acceso global a esa instancia.
- **Por qué:** centraliza el control sobre un recurso compartido (como un *logger*, configuración o gestor de conexiones) evitando duplicados inconsistentes.
- **Cuándo usarlo:**
  - Cuando debe existir exactamente una instancia de una clase en toda la aplicación.
  - Cuando se necesita acceso controlado y bajo demanda (*lazy initialization*) a dicha instancia.
- **Ejemplo:** [Singleton/](Singleton/)

```mermaid
classDiagram
    class Singleton {
        -instance: Singleton$
        -Singleton()
        +getInstance()$ Singleton
    }
```

---

## Estructurales

### Adapter

- **Qué modela:** permite que dos clases con interfaces incompatibles trabajen juntas.
- **Por qué:** convierte la interfaz de una clase (`Adaptee`) en la interfaz que espera el cliente (`Target`), mediante herencia (clases) o composición (objetos).
- **Cuándo usar Adapter de clases o de objetos:**
  - **De clases (herencia):** usa `extends` para reutilizar directamente los métodos de `Adaptee`, siendo el adaptador del mismo tipo que el adaptado.
  - **De objetos (composición):** permite adaptar tanto a `Adaptee` como a cualquiera de sus subclases, delegando explícitamente las llamadas al objeto envuelto.
- **Ejemplos:** [Adapter/Clases/](Adapter/Clases/) | [Adapter/Objetos/](Adapter/Objetos/)

**Versión de clases (herencia):**

```mermaid
classDiagram
    class Client
    class Target {
        <<interface>>
        +request()
    }
    class Adaptee {
        +specificRequest()
    }
    class Adapter {
        +request()
    }

    Client ..> Target
    Target <|.. Adapter
    Adaptee <|-- Adapter
```

**Versión de objetos (composición):**

```mermaid
classDiagram
    class Client
    class Target {
        <<interface>>
        +request()
    }
    class Adaptee {
        +specificRequest()
    }
    class Adapter {
        -adaptee: Adaptee
        +Adapter(adaptee)
        +request()
    }

    Client ..> Target
    Target <|.. Adapter
    Adapter --> Adaptee : adaptee
```

---

### Composite

- **Qué modela:** representa jerarquías parte-todo de forma que los objetos simples (`Leaf`) y los compuestos (`Composite`) se traten de manera uniforme.
- **Por qué:** simplifica el manejo de estructuras en árbol eliminando la necesidad de distinguir entre nodos hoja y contenedores en el código cliente.
- **Cuándo usarlo:**
  - Cuando el dominio forma una jerarquía en árbol (por ejemplo, sistemas de ficheros y directorios).
  - Cuando el cliente debe operar igual sobre un elemento individual y sobre un conjunto compuesto.
- **Ejemplo:** [Composite/](Composite/)

```mermaid
classDiagram
    class Client
    class Component {
        <<interface>>
        +operation()
        +add(c: Component)
        +remove(c: Component)
        +getChild(i: int) Component
    }
    class Leaf {
        +operation()
    }
    class Composite {
        -children: List~Component~
        +operation()
        +add(c: Component)
        +remove(c: Component)
        +getChild(i: int) Component
    }

    Client ..> Component
    Component <|.. Leaf
    Component <|.. Composite
    Composite o--> Component : children
```

---

### Decorator

- **Qué modela:** añade comportamientos o responsabilidades adicionales a un objeto de forma dinámica sin modificar su clase base.
- **Por qué:** ofrece una alternativa flexible a la herencia permitiendo combinar funcionalidades en tiempo de ejecución y evitando la explosión combinatoria de subclases.
- **Cuándo usarlo:**
  - Para aplicar filtros o capas sucesivas sobre una petición u operación.
  - Para añadir y quitar responsabilidades dinámicamente sin tocar la clase concreta original.
  - Cuando se requiere combinar varias ampliaciones de comportamiento en cualquier orden.
- **Ejemplo:** [Decorator/](Decorator/)

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
    }
    class ConcreteComponent {
        +operation()
    }
    class Decorator {
        <<abstract>>
        -wrappedObj: Component
        +Decorator(c: Component)
        +operation()
    }
    class ConcreteDecoratorA {
        +operation()
    }
    class ConcreteDecoratorB {
        +operation()
    }

    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator o--> Component : wraps
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
```

---

## Comportamiento

### Command

- **Qué modela:** encapsula una petición como un objeto independiente, permitiendo parametrizar acciones, retrasar su ejecución (*desacoplamiento temporal*) o soportar deshacer (*undo*).
- **Por qué:** separa al invocador que dispara la acción del receptor que sabe cómo ejecutarla.
- **Cuándo usarlo:**
  - Para desacoplar *quién llama a la acción* de *qué hace la acción*.
  - Para separar el momento en que se crea una petición del momento en que se ejecuta.
  - Para implementar historiales de acciones (`do` / `undo`) o colas de tareas.
  - Combinado con *Composite* permite crear macros (agrupar varios comandos en uno compuesto).
- **Ejemplo:** [Command/](Command/)

```mermaid
classDiagram
    class Client
    class Invoker {
        -command: Command
        +setCommand(c: Command)
        +run()
    }
    class Command {
        <<interface>>
        +execute()
    }
    class Receiver {
        +action()
    }
    class ConcreteCommand {
        -receiver: Receiver
        +execute()
    }

    Client ..> Receiver
    Client ..> ConcreteCommand : creates
    Invoker --> Command
    Command <|.. ConcreteCommand
    ConcreteCommand --> Receiver
```

---

### Observer

- **Qué modela:** define una relación uno-a-muchos en la que un sujeto notifica automáticamente a todos sus observadores suscritos cuando cambia su estado.
- **Por qué:** desacopla al emisor de eventos de los interesados en reaccionar a ellos, permitiendo suscribir y desuscribir observadores dinámicamente.
- **Cuándo usarlo:**
  - Cuando el cambio de estado en un objeto debe propagarse a otros objetos dependientes.
  - Cuando el conjunto de suscriptores puede variar en tiempo de ejecución.
- **Ejemplo:** [Observer/](Observer/)

```mermaid
classDiagram
    class Subject {
        <<abstract>>
        -observers: List~Observer~
        +attach(o: Observer)
        +detach(o: Observer)
        +notifyObservers()
    }
    class ConcreteSubject {
        -subjectState
        +getState()
        +setState()
    }
    class Observer {
        <<interface>>
        +update()
    }
    class ConcreteObserver {
        -observerState
        +update()
    }

    Subject <|-- ConcreteSubject
    Subject o--> Observer : notifies
    Observer <|.. ConcreteObserver
    ConcreteObserver --> ConcreteSubject
```

---

### State

- **Qué modela:** delega el comportamiento dependiente del estado interno de un contexto a objetos que implementan una interfaz común de estado.
- **Por qué:** extrae la lógica condicional dependiente del estado a clases separadas, facilitando añadir nuevos estados sin sobrecargar el contexto.
- **Cuándo usarlo:**
  - Cuando el comportamiento de un objeto cambia drásticamente según su estado interno a lo largo del tiempo.
  - Cuando se quiere evitar grandes bloques `if`/`switch` de estados y gestionar las transiciones internamente entre estados o a través del contexto.
- **Ejemplo:** [State/](State/)

```mermaid
classDiagram
    class Context {
        -state: State
        +setState(s: State)
        +request()
    }
    class State {
        <<interface>>
        +handle()
    }
    class ConcreteStateA {
        +handle()
    }
    class ConcreteStateB {
        +handle()
    }

    Context o--> State
    State <|.. ConcreteStateA
    State <|.. ConcreteStateB
```

---

### Strategy

- **Qué modela:** define una familia de algoritmos o comportamientos intercambiables encapsulados tras una interfaz común.
- **Por qué:** separa la lógica del algoritmo del contexto que lo utiliza y permite cambiar de estrategia en tiempo de ejecución.
- **Cuándo usarlo:**
  - Cuando existen variantes de un mismo algoritmo (descuentos, impuestos, ordenación, compresión...).
  - Cuando la estrategia a aplicar se selecciona dinámicamente según configuración o parámetros de entrada.
  - Para sustituir condicionales rígidos (`if tipo == A ... else if tipo == B ...`).
- **Ejemplo:** [Strategy/](Strategy/)

```mermaid
classDiagram
    class Context {
        -strategy: Strategy
        +setStrategy(s: Strategy)
        +contextInterface()
    }
    class Strategy {
        <<interface>>
        +algorithmInterface()
    }
    class ConcreteStrategyA {
        +algorithmInterface()
    }
    class ConcreteStrategyB {
        +algorithmInterface()
    }
    class ConcreteStrategyC {
        +algorithmInterface()
    }

    Context o--> Strategy
    Strategy <|.. ConcreteStrategyA
    Strategy <|.. ConcreteStrategyB
    Strategy <|.. ConcreteStrategyC
```

---

### Template Method

- **Qué modela:** define el esqueleto de un algoritmo en una clase base, delegando en las subclases la implementación de pasos concretos sin alterar su estructura general.
- **Por qué:** elimina duplicación de código agrupando la lógica común en la superclase y dejando extensibles únicamente las partes variables (`protected abstract`).
- **Cuándo usarlo:**
  - Cuando varios algoritmos comparten la misma secuencia de pasos pero difieren en implementaciones concretas de algunos de ellos.
  - Para evitar código duplicado manteniendo el control del flujo en la clase padre.
- **Ejemplo:** [TemplateMethod/](TemplateMethod/)

```mermaid
classDiagram
    class AbstractClass {
        <<abstract>>
        +templateMethod()
        #primitiveOperation1()*
        #primitiveOperation2()*
    }
    class ConcreteClass {
        #primitiveOperation1()
        #primitiveOperation2()
    }

    AbstractClass <|-- ConcreteClass
```

---

### Visitor

- **Qué modela:** permite definir nuevas operaciones sobre una estructura de objetos sin modificar las clases de los elementos sobre los que opera.
- **Por qué:** separa los algoritmos que recorren la estructura de los propios elementos, evitando sobrecargar las clases del modelo y rompiendo lo menos posible su cohesión.
- **Cuándo usarlo:**
  - Cuando existe una jerarquía estable de elementos sobre la que se necesitan añadir operaciones diversas con frecuencia.
  - Cuando una operación no pertenece conceptualmente a cada clase de la estructura y conviene mantenerla aislada en una clase externa.
- **Ejemplo:** [Visitor/](Visitor/)

```mermaid
classDiagram
    class Client
    class Visitor {
        <<interface>>
        +visitElementA(e: ConcreteElementA)
        +visitElementB(e: ConcreteElementB)
    }
    class ConcreteVisitor1 {
        +visitElementA(e: ConcreteElementA)
        +visitElementB(e: ConcreteElementB)
    }
    class ConcreteVisitor2 {
        +visitElementA(e: ConcreteElementA)
        +visitElementB(e: ConcreteElementB)
    }
    class Element {
        <<interface>>
        +accept(v: Visitor)
    }
    class ConcreteElementA {
        +accept(v: Visitor)
        +operationA()
    }
    class ConcreteElementB {
        +accept(v: Visitor)
        +operationB()
    }
    class ObjectStructure

    Client ..> Visitor
    Client ..> ObjectStructure
    Visitor <|.. ConcreteVisitor1
    Visitor <|.. ConcreteVisitor2
    Element <|.. ConcreteElementA
    Element <|.. ConcreteElementB
    ObjectStructure o--> Element
```

---

## Bibliografía

- [Refactoring.Guru — Patrones de diseño](https://refactoring.guru/es/design-patterns/)
- Gamma, E., Helm, R., Johnson, R., & Vlissides, J. (1994). *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley.
- Apuntes propios elaborados durante la asignatura *Diseño del Software* (EII — Universidad de Oviedo).
