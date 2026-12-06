# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

> **Guía.** Los temas que necesitas saber antes de diseñar. Cada tema, con **dos fuentes independientes** como mínimo.

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |

## 2. Viabilidad técnica (CE 2b)

> **Guía.** Compara **dos alternativas o más** y decide.

| Criterio | Alternativa A: [nombre] | Alternativa B: [nombre] |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | | |
| Coste | | |
| ¿Cubre mis requisitos? | | |
| Principal riesgo | | |

**Decisión y motivo:** [RELLENAR]

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| [RELLENAR] | | |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 [RELLENAR] | |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| [RELLENAR] | |

## 5. Recursos (CE 2e)

> **Guía.** Todo lo que necesitas: personas, equipos, programas y servicios. Con cantidades.

| Recurso | Tipo (personal / material) | Cantidad | Para qué parte |
|---|---|---|---|
| [RELLENAR] | | | |

## 6. Presupuesto (CE 2f)

> **Guía.** Una fila por cada recurso del apartado 5, aunque cueste 0 €.

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| [RELLENAR] | | | | |
| **Total** | | | **[RELLENAR] €** | |

## 7. Financiación (CE 2g)

> **Guía.** Cuánto dinero hace falta para ponerlo en marcha y de dónde sale.

**Dinero necesario para empezar:** [RELLENAR] €

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| [RELLENAR] | | |

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    U["[Persona que lo usa]"] -->|"[qué hace]"| S["[Mi aplicación]"]
    S -->|"[para qué]"| E["[Servicio externo]"]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    U["[Persona que lo usa]"] --> W["[Parte web: tecnología]"]
    W --> S["[Servidor: tecnología]"]
    S --> B[("[Base de datos]")]
```

**Cómo leerlo:** [RELLENAR: 1 o 2 frases]

#### 8.2.2 Datos

```mermaid
erDiagram
    ENTIDAD_A ||--o{ ENTIDAD_B : "tiene"
    ENTIDAD_A {
        int id
        string nombre
    }
    ENTIDAD_B {
        int id
        date fecha
    }
```

**Cómo leerlo:** [RELLENAR]

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| [RELLENAR] | | | |

```mermaid
flowchart LR
    P1["[Pantalla 1]"] -->|"[botón o acción]"| P2["[Pantalla 2]"]
```

**Cómo leerlo:** [RELLENAR]

## 9. Calidad a controlar (CE 2i)

> **Guía.** Tres aspectos o más. El umbral es el mínimo que aceptas.

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Accesibilidad | [RELLENAR] | |
| Rendimiento | [RELLENAR] | |
| Seguridad | [RELLENAR] | |