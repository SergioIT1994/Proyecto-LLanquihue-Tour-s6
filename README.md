# 🚍 Llanquihue Tour App

## 📖 Descripción

Llanquihue Tour App es una aplicación desarrollada en **Java** utilizando **NetBeans IDE**, aplicando los principios de la **Programación Orientada a Objetos (POO)**.

El sistema permite registrar y gestionar distintos servicios turísticos ofrecidos por la empresa, tales como:

- 🚤 Paseos Lacustres
- 🏛️ Excursiones Culturales
- 🍽️ Rutas Gastronómicas

La información de los servicios es cargada desde un archivo de texto (`Informacion.txt`) y almacenada en objetos para su posterior procesamiento.

---

## 📂 Estructura del Proyecto

```text
llanquihuetourapp26
│
├── src
│   ├── data
│   │   └── GestorServicios.java
│   │
│   ├── model
│   │   ├── ServicioTuristico.java
│   │   ├── PaseoLacustre.java
│   │   ├── ExcursionCultural.java
│   │   └── RutaGastronomica.java
│   │
│   └── ui
│       └── main.java
│
└── Informacion.txt
```

---

## 🏗️ Tecnologías Utilizadas

- Java
- NetBeans IDE
- Programación Orientada a Objetos (POO)
- Colecciones (`ArrayList`)
- Lectura de archivos (`File` y `Scanner`)

---

## ⚙️ Funcionalidades

- Cargar servicios turísticos desde un archivo de texto.
- Almacenar la información en objetos.
- Mostrar todos los servicios registrados.
- Filtrar servicios según criterios definidos.
- Utilizar herencia y polimorfismo para representar distintos tipos de servicios.

---

## 📋 Clases Principales

### ServicioTuristico
Clase base que contiene la información común de todos los servicios.

### PaseoLacustre
Representa los paseos en embarcaciones por el lago.

### ExcursionCultural
Representa las excursiones a lugares históricos y culturales.

### RutaGastronomica
Representa las rutas enfocadas en la gastronomía local.

### GestorServicios
Se encarga de cargar la información desde el archivo y gestionar los servicios.

---

## 📄 Formato del Archivo `Informacion.txt`

Ejemplo:

```txt
PL;Navegación por el Lago Llanquihue;4;Catamarán
EC;Museo Colonial Alemán;3;Frutillar
RG;Ruta Sabores del Sur;5;Puerto Varas
```

---

## ▶️ Ejecución

1. Clonar el repositorio:

```bash
git clone https://github.com/usuario/llanquihuetourapp26.git
```

2. Abrir el proyecto en NetBeans.

3. Verificar que el archivo `Informacion.txt` se encuentre en la raíz del proyecto.

4. Ejecutar la clase:

```java
main.java
```

---

## 👨‍💻 Autor

**Sergio Salgado M.**
