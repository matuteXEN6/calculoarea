# CALCULOAREA

## Proyecto Integrador Anual — Laboratorio de Programación (LPR) 2026

**Institución:** E.E.S.T. N.° 1 «Eduardo Ader» — Vicente López  
**Curso:** 5.° año, división 3.ª  
**Materia:** Laboratorio de Programación (LPR)  
**Docentes:** Prof. Mansilla Muñoz York E. y Prof. Ganduglia Yamil  
**Actividad:** Actividad 3 — Enfoque modular y diseño Top-Down (calculadora de área con diana en consola)

---

## Descripción del proyecto

Este repositorio contiene la **Actividad 3** del Laboratorio de Programación. El trabajo consistió en diseñar e implementar una calculadora de área de un círculo aplicando el enfoque **Top-Down** y la **programación modular** en C++.

El programa se organiza en funciones independientes para la entrada de datos, la validación, el cálculo y la salida. Incluye un **filtro de consistencia** que rechaza radios menores o iguales a cero y una representación cualitativa de una **diana de tiro en ASCII** que cambia según la escala del radio ingresado.

Como complemento, se elaboró un informe técnico con estructura **APA v7** y un diagrama de flujo del algoritmo, disponibles en las carpetas `docs/` y `capturas/`.

## Integrantes (Grupo N.° 3)

| Integrante | Rol / tarea asignada |
| --- | --- |
| Sofía Mojica | Análisis de algoritmos y pruebas: diseño del filtro de consistencia y verificación de casos límite. |
| Gabriel Zacarias | Ingeniería de software: desarrollo del módulo matemático, integración del prototipo y revisión de la fórmula. |
| Mateo Roberts | Arquitectura y control de versiones: estructura del repositorio, renderizado de la diana ASCII y gestión de Git/GitHub. |
| Leonel De Armas | Documentación técnica: diagrama de flujo, respuestas al cuestionario y redacción del informe en APA 7. |

## Requisitos previos

1. **Git** instalado.
2. **Visual Studio Code** con las extensiones esenciales:
   - `C/C++` (Microsoft)
   - `Code Runner` (opcional)
3. **Compilador MinGW (GCC/G++)** instalado y agregado a la variable de entorno `PATH`.
4. Verificar la instalación del compilador:

   ```bash
   g++ --version
   ```

## Instalación

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/matuteXEN6/calculoarea.git
   ```

2. Ingresar a la carpeta del proyecto:

   ```bash
   cd calculoarea
   ```

## Estructura del repositorio

```text
CALCULOAREA/
├── .gitignore                          # Archivos y carpetas ignoradas por Git
├── LICENSE                             # Licencia MIT del proyecto
├── README.md                           # Portada técnica y guía de uso (este archivo)
├── docs/
│   └── InformeProyectoCALCULOAREA.pdf  # Informe final en formato APA v7
├── src/
│   └── main.cpp                        # Código fuente modular en C++
└── capturas/
    ├── compilacion_area.png            # Evidencia de compilación y ejecución
    ├── diagrama_flujo.png              # Diagrama de flujo del algoritmo modular
    └── diagrama_tareas.png             # Diagrama del sistema de gestión de tareas
```

## Compilación y ejecución

Ubicado en la raíz del proyecto, ejecutar en la terminal integrada de VS Code (PowerShell):

### 1. Compilación

```bash
g++ src/main.cpp -o src/calculadora_area.exe
```

### 2. Ejecución

```bash
.\src\calculadora_area.exe
```

### 3. Ejemplo de salida

Para un radio de `8` cm:

```text
=====================================================
  CALCULADORA DE AREA MODULAR - ESTUDIANTE: Leonel De Armas
=====================================================
=> Ingrese el radio del circulo/diana (en cm): 8
El área del círculo es: 201.0619 cm²

[SISTEMA] Dibujando escala de la Diana en la RAM...
       .---.
     / .---. \
    | /  O  \ |   -> [DIANA ESTÁNDAR DE TIRO]
    | \  *  / |
     \ '---' /
       '---'
=====================================================
```

Para un radio inválido (`0` o negativo), el programa muestra `[ERROR] El radio debe ser un valor positivo y mayor a cero.` y finaliza con código de salida `1`.

## Escalas de la diana

| Radio ingresado | Representación |
| --- | --- |
| `0 < radio ≤ 5` cm | Diana mini / compacta |
| `5 < radio ≤ 12` cm | Diana estándar de tiro |
| `radio > 12` cm | Diana gigante de cobertura |

La diana es un recurso de gamificación: las plantillas son fijas y no guardan proporción métrica con el área calculada.

## Evidencias

Las imágenes se encuentran en la carpeta [`capturas/`](capturas/):

- `compilacion_area.png`: compilación y ejecución del programa.
- `diagrama_flujo.png`: diagrama de flujo del algoritmo modular.
- `diagrama_tareas.png`: diagrama de flujo del sistema de gestión de tareas (desafío Top-Down).

## Informe

El informe técnico completo, con estructura formal **APA v7**, se encuentra en:

[`docs/InformeProyectoCALCULOAREA.pdf`](docs/InformeProyectoCALCULOAREA.pdf)

## Licencia

Este proyecto se distribuye bajo la licencia **MIT**. Consultar el archivo [`LICENSE`](LICENSE) para más información.
