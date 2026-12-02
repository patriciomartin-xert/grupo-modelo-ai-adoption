# Plan Estratégico y Pitch Definitivo: Grupo Modelo · AI Adoption Platform
**Preparación Ejecutiva para la Reunión con Jorge Tenorio y Osvaldo Trujillo**  
**Oportunidad Salesforce**: `GMSD-154673-Grupo Modelo, S.A.B. de C.V.`  
**Cuenta**: Grupo Modelo, S. de R.L. de C.V. (AB InBev)  
**Fecha & Hora**: 24 de noviembre de 2026, 12:00 PM – 12:30 PM  
**Líder de la Oportunidad**: Patricio Martin — Xertica AI  

---

## 1. La Oportunidad en Cifras (Brief Oficial Xertica)

| Dimensión | Dato Clave | Impacto para la Propuesta Xertica |
| :--- | :--- | :--- |
| **Ingresos** | \$139,128 MDP anuales | Cuenta de máxima prioridad (Tier 1 Enterprise). |
| **Fuerza Laboral** | ~30,000 empleados directos | Potencial masivo de licenciamiento, adopción y automatización. |
| **Red Comercial Directa** | Hasta **10,000 tiendas Modelorama** | Necesidad crítica de digitalización del personal de primera línea. |
| **Canal Tradicional** | **>300,000 tienditas** abastecidas (MiMercado/BEES) | Carga operativa extrema en pedidos, cobranza y créditos comerciales. |
| **Infraestructura Industrial** | 21 plantas en total (cervecerías y operaciones verticales) | Silos de datos en SAP; dificultad para extraer métricas de producción en tiempo real. |
| **Correo Actual Detectado** | **Zoho Mail** (en dominios operativos/franquicias) | Oportunidad directa de upgrade/consolidación hacia **Google Workspace Enterprise**. |
| **Clientes Similares Xertica** | AJE Group (\$950K), Impulsora Azucarera (\$4.5M), Procafecol (\$738K), Coppel (\$20K+ AppSheet y GWS). | Credenciales probadas en bebidas, embotelladoras y gran consumo. |

---

## 2. Los Interlocutores Clave Identificados (Targeting)

Aprovechando la inteligencia de contactos de Apollo/Lusha, estos son los perfiles a los que debemos apuntar la conversación y los casos de uso:

```mermaid
flowchart TD
    CEO["Daniel Cocenzo<br/><b>President</b><br/><i>daniel.cocenzo@gmodelo.com.mx</i>"]
    DTC["Alejandro Gutierrez Cuellar / Ricardo Falcon<br/><b>VP Direct to Consumer (DTC) & Modelorama</b><br/><i>alejandro.gutierrez@gmodelo.com.mx</i>"]
    AI["Cinthya Urbina<br/><b>Head of AI Business Transformation</b><br/><i>cynthia.urbina@gmodelo.com.mx</i>"]
    BI["Bruna Dos Santos Neves<br/><b>Digital Insights Head</b><br/><i>bruna.neves@gmodelo.com.mx</i>"]

    CEO --- DTC
    CEO --- AI
    AI --- BI
```

* **Cinthya Urbina (Head of AI Business Transformation)**: Nuestra aliada natural. Es la dueña de la agenda de IA. Busca gobernanza, evitar el *Shadow AI*, orquestar casos con impacto medible en el negocio y crear un Centro de Excelencia (CoE).
* **Alejandro Gutiérrez Cuéllar / Ricardo Falcón (VP DTC & Own Business)**: Dueños de la rentabilidad de las **10,000 tiendas Modelorama**. Necesitan visibilidad de aperturas, mermas e incidencias de piso.
* **Bruna Dos Santos Neves (Digital Insights Head)**: Interesada en unificar fuentes omnicanal de marketing y ventas (analítica predictiva en tiempo real).

---

## 3. Oferta de Entrada: Land & Expand con el Framework 3x4

Para entrar sin fricción comercial ni barreras burocráticas largas, la propuesta se estructura en un **Piloto de Entrada (Land)** que escala hacia la **Transformación Agéntica (Expand)**:

```mermaid
flowchart LR
    subgraph LAND["1. PILOTO DE ENTRADA (4 Semanas)"]
        L1["<b>App Operativa Modelorama</b><br/>AppSheet en 20-50 tiendas<br/><i>Benchmark Coppel (79 técnicos)</i>"]
    end

    subgraph EXPAND1["2. HABILITACIÓN & GOBERNANZA"]
        E1["<b>AI Adoption Platform</b><br/>Diagnóstico A1 + Gobernanza A2<br/>Sponsor: Cinthya Urbina"]
    end

    subgraph EXPAND2["3. AGENTES & ESCALAMIENTO"]
        A1["<b>Agente WhatsApp Tienditas</b><br/>(300k microcomerciantes)"]
        A2["<b>RAG Producción SAP</b><br/>(21 Plantas Cerveceras)"]
    end

    LAND --> EXPAND1 --> EXPAND2
```

### Las 4 Soluciones "Ready-to-Deploy" para Grupo Modelo

#### 1. App Operativa Modelorama (La Puerta de Entrada — Caso Coppel)
* **Dolor de Modelo**: 10,000 tiendas propias sin reporte estandarizado ni en tiempo real de apertura, inventario, refrigeración e incidencias.
* **Solución Xertica**: Aplicación móvil en **AppSheet** para el personal de tienda con sincronización automática a BigQuery/Sheets y alertas a supervisores.
* **Referencia Xertica**: **COPPEL S.A. DE C.V.** (`COPP-107382` — App de Reparación de Celulares, 7 módulos, 79 técnicos en 20 talleres, migrado de Access).
* **Oferta Piloto**: 4 semanas en un clúster piloto de tiendas Modelorama.

#### 2. Agente Conversacional para las 300,000 Tienditas (Canal Tradicional / BEES)
* **Dolor de Modelo**: Abastecen a cientos de miles de tenderos con dudas recurrentes sobre estatus de pedidos, días de entrega y límites de crédito que saturan a la fuerza de ventas.
* **Solución Xertica**: Asistente automatizado por WhatsApp conectado a Vertex AI / APIs de BEES y SAP.
* **Referencia Xertica**: **Poder Judicial** (`PJUD-129891` — Chatbot Conversacional, \$329K Net).

#### 3. Buscador Inteligente de Producción (RAG sobre SAP)
* **Dolor de Modelo**: 21 plantas industriales con datos dispersos en SAP. Extraer un reporte consolidado toma horas o días a los gerentes de planta.
* **Solución Xertica**: Buscador corporativo en lenguaje natural (Vertex AI Search) para consultar niveles de stock, molienda y capacidad de envasado en segundos.
* **Referencia Xertica**: **AJE Group (Grupo Embotellador ATIC)** (`AJEG-126938` — Agentspace, \$6K Net / \$950K cuenta total).

#### 4. Torre de Control de Distribución y Flota
* **Dolor de Modelo**: Monitoreo y visibilidad de despachos hacia canal tradicional y Modeloramas.
* **Solución Xertica**: Tablero en Google Cloud que cruza geolocalización de camiones con pedidos pendientes.
* **Referencia Xertica**: **FEAM** (`SDED-111025` — \$1.1M Net).

---

## 4. Guion Exacto para la Reunión con Jorge Tenorio y Osvaldo (12:00 PM)

### ⏱️ Minutos 0 a 8: Encuadre Estratégico & Validar el Lead
> *"Jorge, Osvaldo: estuve analizando a fondo el brief y la cuenta que nos asignó Ingrid en Salesforce (`GMSD-154673`). Grupo Modelo es un monstruo de \$139 mil millones de pesos y 30,000 empleados, con dos frentes masivos: 10,000 tiendas Modelorama propias y más de 300,000 tienditas en el canal tradicional.*  
> *Además, identificamos a su **Head of AI Business Transformation, Cinthya Urbina**, y al **VP de DTC, Alejandro Gutiérrez**.  
> *Para alinear el tiro antes de avanzar: ¿quién nos buscó o cuál es el origen puntual de este requerimiento? ¿Viene por la parte de modernización de correo/colaboración (vimos que operan Zoho Mail en ciertos frentes) o viene por la agenda de IA y digitalización operativa?"*

### ⏱️ Minutos 8 a 20: La Propuesta de Valor (Land & Expand)
> *"Para abordar a un gigante como Modelo no podemos llegar con una propuesta abstracta ni con horas sueltas. Debemos usar la metodología que ya nos funcionó en **Coppel** y **Liverpool**:*  
> 1. *En **Coppel** migramos a 65,000 usuarios y ganamos tracción en piso creando una app en **AppSheet** para 79 técnicos en 20 talleres. Eso mismo es el piloto perfecto para las **tiendas Modelorama**: una app de 4 semanas para reportes de apertura, inventario e incidencias.*  
> 2. *En **Liverpool** tenemos el scorecard de 97,000 usuarios con 85% de adopción activa: sabemos exactamente cómo llevar a una empresa de gran escala desde el correo y chat hasta la colaboración analítica y automatización con IA.*  
> 3. *Para Cinthya Urbina (Head de IA), el gancho es el **Framework de AI Adoption Platform**: el Paquete de Fundación con Diagnóstico de Madurez (A1), Política de Gobernanza (A2) y el Workshop C-Level (A3) para que no tengan fugas de datos comerciales."*

### ⏱️ Minutos 20 a 28: Acordar el Siguiente Paso Comercial
> *"Les propongo que salgamos de esta llamada con un plan de dos vías:*  
> * **Vía A (Operativa / Quick Win)**: Presentar el **Piloto de 4 semanas de AppSheet para Modelorama** con Alejandro Gutiérrez (VP DTC), apalancando el caso de éxito de Coppel.*  
> * **Vía B (Estratégica / AI Adoption)**: Solicitar una sesión de descubrimiento con **Cinthya Urbina** para presentarle el programa **AI Superpowers** y la arquitectura de agentes (Buscador RAG de producción sobre SAP y Bot de WhatsApp para las 300k tienditas).*  
> *¿Están de acuerdo en que preparemos el deck ejecutivo combinando estas dos credenciales (Coppel + Liverpool) para pedir la llamada esta misma semana?"*

### ⏱️ Minutos 28 a 30: Cierre y Asignación de Tareas
* Patricio ajusta el deck de credenciales con las láminas de Coppel, Liverpool y los 4 casos de uso de Modelo.
* Jorge/Osvaldo validan el canal de introducción comercial hacia Cinthya Urbina o Alejandro Gutiérrez.
