# Angular Standalone Architecture — Best Practices

---

> 📐 Ejemplo práctico de arquitectura profesional en Angular (Standalone)  
> Este proyecto no está orientado a ejecución productiva, sino a demostrar cómo organizar correctamente una aplicación escalable y mantenible.

---

## ¿Por qué es importante la estructura en Angular?

En proyectos reales, la diferencia entre un código mantenible y uno caótico **no está en la lógica… está en la organización**.

### Una mala estructura genera:

- ❌ Código duplicado  
- ❌ Difícil escalabilidad  
- ❌ Dependencias acopladas  
- ❌ Baja mantenibilidad  

### Una buena arquitectura permite:

- ✅ Separación clara de responsabilidades  
- ✅ Reutilización de componentes  
- ✅ Escalabilidad a nivel enterprise  
- ✅ Facilitar el trabajo en equipo  

---

## Enfoque: Angular Standalone

Este proyecto utiliza **Standalone Components**, eliminando la necesidad de `NgModules` tradicionales.

### Beneficios:

- 🔹 Imports explícitos por componente  
- 🔹 Arquitectura más clara y moderna  

---

## 🏛️ Estructura del Proyecto

```bash
src/app/
│
├── core/
│   ├── services/
│   ├── guards/
│   ├── interceptors/
│   └── layout/
│
├── shared/
│   ├── components/
│   │   ├── header/
│   │   ├── footer/
│   │   └── loading-spinner/
│   ├── pipes/
│   ├── directives/
│   └── models/
│
├── features/
│   ├── home/
│   │   ├── pages/
│   │   │   └── home-page/
│   │   │       ├── home-page.ts
│   │   │       ├── home-page.html
│   │   │       ├── home-page.scss
│   │   │       └── components/
│   │   │           ├── home-banner/
│   │   │           └── home-list/
│   │   └── services/
│   │
│   └── profile/
│       ├── pages/
│       │   └── profile-page/
│       │       ├── profile-page.ts
│       │       ├── profile-page.html
│       │       ├── profile-page.scss
│       │       └── components/
│       │           ├── profile-card/
│       │           └── profile-stats/
│       └── services/
│
├── app.routes.ts
└── app.ts
```

---

## 🔍 Explicación por capas

### `core/` → Núcleo de la aplicación

Contiene lógica global que se inicializa una sola vez:

- `services/` → servicios singleton (auth, api, etc.)
- `guards/` → protección de rutas
- `interceptors/` → manejo de HTTP (tokens, errores)
- `layout/` → estructura base (header, footer, shell)

**Nunca depende de `features` ni `shared`**

---

### `shared/` → Reutilización

♻️ Componentes y utilidades reutilizables en toda la app:

- `components/` → header, footer, spinner
- `pipes/` → transformaciones
- `directives/` → comportamiento reutilizable
- `models/` → interfaces/tipos

**Regla clave:**  
Si se usa en más de una feature → va en `shared`

---

### `features/` → Dominio funcional

Cada carpeta representa una funcionalidad aislada:

Ejemplo:

- `home`
- `profile`

Cada feature contiene:

- `pages/` → vistas principales  
- `components/` → componentes internos de esa página  
- `services/` → lógica específica del dominio  

Esto permite escalar fácilmente la app sin romper otras partes

---

## 📌 Buenas prácticas aplicadas

- ✔ Separación por dominio (feature-based architecture)  
- ✔ Componentes desacoplados  
- ✔ Reutilización real con `shared`  
- ✔ Uso de Standalone Components  
- ✔ Organización escalable tipo enterprise  
- ✔ Layout centralizado  
- ✔ Evitar dependencia cruzada entre features  

---

## ⚠️ Anti-patrones evitados

- 🚫 Todo en `app/` sin estructura  
- 🚫 Componentes globales dentro de pages  
- 🚫 Duplicación de lógica  
- 🚫 Acoplamiento entre módulos  
- 🚫 Uso innecesario de NgModules  

---

## 🧪 Objetivo del proyecto

Este repositorio fue creado para:

- 📚 Aprender arquitectura profesional en Angular  
- 🧠 Entender separación de responsabilidades  
- 🏗️ Aplicar buenas prácticas reales de la industria  
- 💼 Servir como referencia para proyectos reales  

---

## 👨‍💻 Autor

**Alonso Gómez Carreño**  
Desarrollador Mobile & Fullstack  

---

## ⭐ Conclusión

> Una buena arquitectura no es opcional.  
> Es lo que permite que tu proyecto crezca sin volverse inmanejable.
