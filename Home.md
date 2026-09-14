# Wiki del Proyecto — SmartTrip Planner

## Equipo: SmartTrip Planner

**SmartTrip Planner** es una aplicación web desarrollada por el equipo **Modo Avión**, cuyo objetivo es facilitar la planificación de viajes mediante la centralización de información relacionada con vuelos, alojamiento, actividades, mapas, presupuesto e itinerarios.

---

# 📑 Índice de Contenidos

1. [🌎 Visión General del Proyecto](#1-🌎-visión-general-del-proyecto)
2. [📋 Gestión de Requerimientos](#2-gestión-de-requerimientos)
   - [2.1 Casos de Uso / Historias de Usuario](#21-casos-de-uso--historias-de-usuario)
3. [🏗️ Arquitectura y Diseño](#3-🏗️-arquitectura-y-diseño)
   - [3.1 Arquitectura General](#31-arquitectura-general)
   - [3.2 Arquitectura por Capas](#32-arquitectura-por-capas)
   - [3.3 Flujo de Comunicación](#33-flujo-de-comunicación)
   - [3.4 Componentes Principales](#34-componentes-principales)
   - [3.5 Integración con Servicios Externos](#35-integración-con-servicios-externos)
   - [3.6 Organización del Backend](#36-organización-del-backend)
   - [3.7 Principios de Diseño](#37-principios-de-diseño)
4. [🛠️ Componentes y Tecnologías](#4-🛠️-componentes-y-tecnologías)
   - [4.1 Frontend](#41-frontend)
   - [4.2 Backend](#42-backend)
   - [4.3 Base de Datos](#43-base-de-datos)
   - [4.4 Automatización](#44-automatización)

---

# 1. 🌎 Visión General del Proyecto

## ✈️ SmartTrip Planner

**SmartTrip Planner** es una aplicación web diseñada para ayudar a los usuarios a planificar viajes de manera eficiente y personalizada.

La plataforma busca centralizar en un solo lugar la información necesaria para organizar un viaje, integrando datos relacionados con:

- Vuelos.
- Alojamiento.
- Lugares y actividades.
- Mapas y rutas.
- Itinerarios.
- Presupuesto.
- Colaboradores.

El sistema utiliza las preferencias proporcionadas por el usuario, como sus intereses, presupuesto y fechas disponibles, para facilitar la creación y organización de un itinerario personalizado.

---

## 🔴 El Problema

Planear un viaje suele ser un proceso fragmentado y poco organizado.

Actualmente, un usuario puede necesitar utilizar diferentes plataformas para completar una misma planificación:

- Una plataforma para consultar vuelos.
- Otra para buscar alojamiento.
- Google Maps para consultar ubicaciones y calcular distancias.
- Diferentes sitios web para buscar actividades.
- Hojas de cálculo o notas para controlar el presupuesto.
- Diferentes aplicaciones para guardar la información del viaje.

Esta fragmentación genera:

- Pérdida de tiempo.
- Fatiga de decisión.
- Información dispersa.
- Dificultad para organizar las actividades.
- Dificultad para controlar el presupuesto.
- Problemas para relacionar alojamiento, actividades y transporte.

---

## 🎯 Objetivo del Sistema

El objetivo principal de SmartTrip Planner es **centralizar la información necesaria para planear un viaje en una sola plataforma**.

El sistema busca permitir que el usuario pueda:

- Crear y configurar viajes.
- Definir sus preferencias.
- Consultar vuelos.
- Buscar y guardar alojamiento.
- Buscar actividades.
- Filtrar actividades según las fechas.
- Recibir recomendaciones según sus intereses.
- Generar itinerarios automáticamente.
- Organizar actividades.
- Controlar el presupuesto.
- Consultar lugares mediante mapas.
- Calcular tiempos de traslado.
- Guardar sus itinerarios.
- Exportar itinerarios a PDF.
- Monitorear precios de vuelos.
- Invitar colaboradores a sus viajes.

---

## 📌 Alcance

El alcance inicial del sistema comprende las funcionalidades necesarias para gestionar un viaje desde su configuración hasta la consulta y organización del itinerario.

### Funcionalidades incluidas

- Registro de usuarios.
- Inicio de sesión.
- Creación de viajes.
- Definición de preferencias.
- Gestión de itinerarios.
- Recomendación de actividades.
- Filtrado por fechas.
- Control de presupuesto.
- Generación automática de itinerarios.
- Integración con mapas.
- Cálculo de tiempos de traslado.
- Gestión de alojamiento.
- Consulta de vuelos.
- Panel de control.
- Guardado de itinerarios.
- Visualización de costos.
- Reordenamiento de actividades.
- Verificación de conectividad del alojamiento.
- Exportación a PDF.
- Monitoreo de precios.
- Colaboración en viajes.

---

# 💡 Ideas Clave del Sistema

## 1. Itinerarios Inteligentes y Personalizados

La aplicación toma diferentes variables proporcionadas por el usuario:

- **Intereses:** cultura, gastronomía, aventura, relax, entre otros.
- **Presupuesto:** límite económico disponible.
- **Tiempo disponible:** fechas y duración del viaje.

Con base en estos datos, el sistema puede recomendar actividades y generar un itinerario que tenga en cuenta las restricciones definidas.

---

## 2. Integración Estratégica de APIs

SmartTrip Planner utiliza servicios externos para complementar las funcionalidades de mapas, vuelos y comunicación.

### 🗺️ Google Maps API

Se utilizará para:

- Geolocalización.
- Visualización del mapa.
- Ubicación de lugares.
- Cálculo de rutas.
- Estimación de tiempos de traslado.
- Consulta de distancias.

### ✈️ API de Vuelos

Se utilizará para consultar:

- Opciones de vuelos.
- Origen y destino.
- Fechas.
- Horarios.
- Precios.

### 📧 Servicio de Correo

Se utilizará para:

- Enviar invitaciones a colaboradores.
- Enviar notificaciones relacionadas con cambios de precios de vuelos.

---

## 3. Centralización de Información

La aplicación funciona como un panel de control unificado donde el usuario puede consultar:

- Su vuelo.
- Su alojamiento.
- Sus actividades.
- Su itinerario.
- Su presupuesto.
- Sus lugares de interés.
- Los tiempos de traslado.

---

## 4. Eficiencia en la Toma de Decisiones

Al relacionar la información del viaje, el sistema busca reducir la cantidad de decisiones que el usuario debe tomar manualmente.

Por ejemplo, al seleccionar un alojamiento, el sistema puede utilizar información geográfica para ayudar a determinar qué tan conveniente es su ubicación respecto a las actividades planeadas.

---

## 👥 Stakeholders

| Stakeholder | Interés / Participación |
|---|---|
| **Usuarios viajeros** | Utilizar la plataforma para planificar y gestionar sus viajes. |
| **Equipo de desarrollo** | Diseñar, desarrollar, probar y mantener el sistema. |
| **Proveedores de APIs** | Proporcionar servicios externos de mapas, vuelos y comunicación. |
| **Docentes / equipo académico** | Evaluar el proyecto y el cumplimiento de los objetivos del curso. |

---

# 2. 📋 Gestión de Requerimientos

La gestión de requerimientos de SmartTrip Planner se realiza mediante **Historias de Usuario (HU)** y su correspondiente representación mediante **Casos de Uso (CU)**.

Las Historias de Usuario representan las necesidades funcionales desde la perspectiva del usuario, mientras que los Casos de Uso permiten representar las interacciones entre los actores y el sistema.

---

# 2.1 📖 Casos de Uso / Historias de Usuario

## Actores

### 👤 Usuario

Es el actor principal del sistema.

Puede:

- Registrarse.
- Iniciar sesión.
- Crear viajes.
- Definir preferencias.
- Gestionar itinerarios.
- Buscar actividades.
- Consultar vuelos.
- Gestionar alojamiento.
- Controlar presupuesto.
- Compartir viajes.

### 🗺️ Google Maps API

Servicio externo utilizado para:

- Consultar ubicaciones.
- Mostrar mapas.
- Calcular rutas.
- Obtener tiempos de traslado.
- Consultar distancias.

### ✈️ API de Vuelos

Servicio externo utilizado para:

- Consultar vuelos.
- Consultar precios.
- Obtener información de vuelos registrados.

### 📧 Servicio de Correo

Servicio externo utilizado para:

- Enviar notificaciones de cambios de precios.
- Enviar invitaciones a colaboradores.

---

# Diagrama de Casos de Uso

El sistema se representa mediante **22 casos de uso**, correspondientes a las **22 Historias de Usuario** definidas para el proyecto.

Los casos de uso se encuentran organizados mediante los siguientes paquetes:

- **Autenticación**
- **Gestión del Viaje**
- **Gestión del Itinerario**
- **Actividades y Presupuesto**
- **Alojamiento**
- **Mapas y Ubicaciones**
- **Vuelos**
- **Colaboración**
- **Panel**

### Diagrama

<img width="1500" height="811" alt="CASOS DE USO PROYECTO" src="https://github.com/user-attachments/assets/8813ea00-76f1-4a9a-af16-f488fd5232e2" />

---

# Trazabilidad entre Historias de Usuario y Casos de Uso

| HU | Historia de Usuario | Caso de Uso |
|---|---|---|
| HU-001 | Registro de usuario | CU-001 — Registrarse |
| HU-002 | Inicio de sesión | CU-002 — Iniciar sesión |
| HU-003 | Crear un viaje | CU-003 — Crear un viaje |
| HU-004 | Visualización del itinerario | CU-004 — Visualizar el itinerario |
| HU-005 | Filtro de fechas | CU-005 — Filtrar actividades por fechas |
| HU-006 | Sistema de recomendación simple | CU-006 — Recomendar actividades por intereses |
| HU-007 | Control de presupuesto | CU-007 — Controlar presupuesto |
| HU-008 | Generación automática del itinerario | CU-008 — Generar itinerario automáticamente |
| HU-009 | Consultar lugares en el mapa | CU-009 — Consultar lugares en el mapa |
| HU-010 | Calcular tiempos de traslado | CU-010 — Calcular tiempos de traslado |
| HU-011 | Buscar y seleccionar alojamiento | CU-011 — Buscar y seleccionar alojamiento |
| HU-012 | Definir preferencias de viaje | CU-012 — Definir preferencias de viaje |
| HU-013 | Visualizar panel de control unificado | CU-013 — Visualizar panel de control unificado |
| HU-014 | Consultar vuelos | CU-014 — Consultar vuelos |
| HU-015 | Guardar y consultar itinerarios | CU-015 — Guardar y consultar itinerarios |
| HU-016 | Visualizar costo acumulado | CU-016 — Visualizar costo acumulado |
| HU-017 | Reordenar actividades | CU-017 — Reordenar actividades |
| HU-018 | Verificar conectividad del hotel | CU-018 — Verificar conectividad del hotel |
| HU-019 | Exportar itinerario a PDF | CU-019 — Exportar itinerario a PDF |
| HU-020 | Monitorear precios de vuelos | CU-020 — Monitorear precios de vuelos |
| HU-021 | Invitar colaboradores al viaje | CU-021 — Invitar colaboradores al viaje |
| HU-022 | Guardar un alojamiento | CU-022 — Guardar un alojamiento |

---

# CU-001 — Registrarse

**Historia de Usuario:** HU-001

### Actor

Usuario.

### Descripción

Permite que un usuario que no posee una cuenta cree una cuenta proporcionando su nombre, correo electrónico y contraseña.

### Reglas de negocio

- Los campos requeridos deben estar diligenciados.
- El correo electrónico no debe estar registrado previamente.
- La contraseña debe cumplir las condiciones definidas por el sistema.

### Criterios de aceptación

- Con información válida se crea la cuenta.
- Si el correo ya existe, se informa al usuario.
- Si falta un campo obligatorio, se indica.
- Si la contraseña es inválida, se informa el error.

---

# CU-002 — Iniciar sesión

**Historia de Usuario:** HU-002

### Actor

Usuario.

### Descripción

Permite a un usuario registrado acceder a su cuenta.

### Reglas de negocio

- El usuario debe estar registrado.
- El correo y contraseña son obligatorios.
- Las credenciales deben ser válidas.

### Criterios de aceptación

- Credenciales correctas permiten el acceso.
- Contraseña incorrecta genera un mensaje de credenciales inválidas.
- Correo no registrado genera un mensaje de credenciales inválidas.
- Campos faltantes deben ser indicados.

---

# CU-003 — Crear un viaje

**Historia de Usuario:** HU-003

### Actor

Usuario.

### Descripción

Permite crear un nuevo viaje especificando destino, fechas, presupuesto e intereses.

### Reglas de negocio

- El usuario debe estar autenticado.
- El destino es obligatorio.
- La fecha de regreso no puede ser anterior a la fecha de inicio.

### Criterios de aceptación

- Con información válida se crea el viaje.
- Si falta el destino se solicita.
- Si las fechas son inválidas se muestra un error.
- Después de crear el viaje se muestra su información.

---

# CU-004 — Visualizar el itinerario

**Historia de Usuario:** HU-004

### Actor

Usuario.

### Descripción

Permite visualizar la estructura del itinerario organizada según los días del viaje.

### Reglas de negocio

- El itinerario debe utilizar el rango de fechas del viaje.
- Las actividades pueden agregarse a días específicos.

### Criterios de aceptación

- Se genera una estructura por cada día del viaje.
- Al seleccionar un día se pueden agregar actividades.

---

# CU-005 — Filtrar actividades por fechas

**Historia de Usuario:** HU-005

### Actor

Usuario.

### Descripción

Permite mostrar únicamente actividades disponibles durante las fechas del viaje.

### Reglas de negocio

- Una actividad debe estar disponible en al menos uno de los días del viaje.
- Las actividades fuera del rango no deben mostrarse.

### Criterios de aceptación

- Se muestran actividades disponibles.
- Si no existen opciones, se informa al usuario.

---

# CU-006 — Recomendar actividades por intereses

**Historia de Usuario:** HU-006

### Actor

Usuario.

### Descripción

Permite recomendar actividades que coincidan con los intereses seleccionados.

### Reglas de negocio

- Las actividades deben tener categorías o etiquetas.
- Una actividad puede ser recomendada cuando comparte al menos un interés.
- Si no existen intereses, el sistema solicita seleccionar uno.

### Criterios de aceptación

- Con intereses se muestran actividades compatibles.
- Sin intereses se solicita seleccionar uno.

---

# CU-007 — Controlar presupuesto

**Historia de Usuario:** HU-007

### Actor

Usuario.

### Descripción

Permite controlar el costo acumulado de las actividades frente al presupuesto definido.

### Reglas de negocio

- Agregar una actividad actualiza el costo.
- Superar el presupuesto genera una alerta.
- Eliminar una actividad recalcula el total.

### Criterios de aceptación

- Se actualiza el costo al agregar actividades.
- Se muestra una alerta al superar el presupuesto.
- El costo se recalcula al eliminar actividades.

---

# CU-008 — Generar itinerario automáticamente

**Historia de Usuario:** HU-008

### Actor

Usuario.

### Descripción

Permite generar automáticamente un itinerario teniendo en cuenta fechas, intereses y presupuesto.

### Reglas de negocio

- Las actividades deben coincidir con los intereses.
- El costo total no debe superar el presupuesto.
- Las actividades deben distribuirse entre los días disponibles.

### Criterios de aceptación

- Las actividades se distribuyen entre los días.
- El presupuesto no es superado.
- Las actividades corresponden a los intereses.
- Si no existen suficientes actividades compatibles, se informa que el itinerario está parcialmente completo.

---

# CU-009 — Consultar lugares en el mapa

**Historia de Usuario:** HU-009

### Actores

Usuario / Google Maps API.

### Descripción

Permite visualizar destinos y lugares recomendados en un mapa.

### Reglas de negocio

- El destino debe contar con una ubicación válida.
- Los lugares recomendados deben poder representarse mediante marcadores.

### Criterios de aceptación

- Se muestra el destino.
- Los lugares aparecen como marcadores.
- Al seleccionar un lugar se muestra su información.

---

# CU-010 — Calcular tiempos de traslado

**Historia de Usuario:** HU-010

### Actores

Usuario / Google Maps API.

### Descripción

Permite conocer el tiempo estimado de traslado entre actividades consecutivas.

### Reglas de negocio

- Las actividades deben tener ubicaciones válidas.
- Se deben considerar diferentes medios de transporte.
- Un traslado superior a 120 minutos genera una advertencia.

### Criterios de aceptación

- Se muestran tiempos para caminar, transporte público y automóvil.
- Se muestra una advertencia cuando el traslado supera 120 minutos.
- Consultas repetidas deben responder sin una demora perceptible.

---

# CU-011 — Buscar y seleccionar alojamiento

**Historia de Usuario:** HU-011

### Actores

Usuario / Google Maps API.

### Descripción

Permite buscar y seleccionar el alojamiento principal del itinerario.

### Reglas de negocio

- El alojamiento debe seleccionarse mediante búsqueda o autocompletado.
- Se debe almacenar su ubicación.
- Puede utilizarse como punto inicial y final de los traslados diarios.

### Criterios de aceptación

- Se puede seleccionar un alojamiento.
- Se guarda su ubicación.
- Se muestra un marcador.
- Sus coordenadas se utilizan en los traslados.

---

# CU-012 — Definir preferencias de viaje

**Historia de Usuario:** HU-012

### Actor

Usuario.

### Descripción

Permite definir la información base del viaje.

### Reglas de negocio

- Origen, destino y fechas son obligatorios.
- Intereses y presupuesto son opcionales.
- Las fechas deben ser válidas.

### Criterios de aceptación

- Con datos válidos se guarda la información.
- Los campos faltantes se indican.
- Las fechas inválidas generan un error.
- Se permite continuar sin intereses ni presupuesto.

---

# CU-013 — Visualizar panel de control unificado

**Historia de Usuario:** HU-013

### Actor

Usuario.

### Descripción

Permite centralizar la información principal del viaje en un único panel.

### Reglas de negocio

El panel integra:

- Mapa.
- Cronograma.
- Información logística.
- Vuelos.
- Alojamiento.
- Actividades.

### Criterios de aceptación

- Se muestra la información registrada.
- En pantallas menores a 768 px se prioriza el cronograma.
- Si no existe destino se solicita ingresar la información base.

---

# CU-014 — Consultar vuelos

**Historia de Usuario:** HU-014

### Actores

Usuario / API de Vuelos.

### Descripción

Permite consultar opciones de vuelo según origen, destino y fechas.

### Reglas de negocio

- Origen, destino y fechas son obligatorios.

### Criterios de aceptación

- Con información válida se realiza la consulta.
- Si existen vuelos se muestran.
- Si no existen vuelos se informa.
- Si faltan datos se solicita completarlos.

---

# CU-015 — Guardar y consultar itinerarios

**Historia de Usuario:** HU-015

### Actor

Usuario.

### Descripción

Permite guardar itinerarios asociados a una cuenta para consultarlos posteriormente.

### Reglas de negocio

- El usuario debe estar registrado.
- El itinerario debe asociarse a su cuenta.

### Criterios de aceptación

- Se puede guardar un itinerario.
- Los itinerarios aparecen en "Mis viajes".
- Se pueden consultar sus actividades y lugares.
- Si no existen itinerarios se muestra un estado vacío.

---

# CU-016 — Visualizar costo acumulado

**Historia de Usuario:** HU-016

### Actor

Usuario.

### Descripción

Permite visualizar el costo acumulado de vuelos, alojamiento y actividades.

### Reglas de negocio

El sistema calcula el porcentaje del presupuesto utilizado.

### Criterios de aceptación

- Se muestra el porcentaje gastado.
- Por debajo del 75 % se muestra un estado favorable.
- Por encima del 95 % se muestra un estado crítico.

---

# CU-017 — Reordenar actividades

**Historia de Usuario:** HU-017

### Actor

Usuario.

### Descripción

Permite modificar el orden de las actividades dentro de un mismo día mediante arrastrar y soltar.

### Reglas de negocio

- Solo se permite reordenar dentro del mismo día.
- Se deben recalcular los tiempos de traslado afectados.

### Criterios de aceptación

- El usuario puede modificar el orden.
- El cambio se guarda.
- Se recalculan los traslados.
- Mover una actividad a otro día es rechazado.

---

# CU-018 — Verificar conectividad del hotel

**Historia de Usuario:** HU-018

### Actores

Usuario / Google Maps API.

### Descripción

Permite visualizar gráficamente la distancia entre el alojamiento y las actividades.

### Criterios de aceptación

- Se muestra una línea entre el alojamiento y las actividades.
- Al pasar sobre la línea se muestra la distancia.
- Al desactivar la función desaparece la línea.

---

# CU-019 — Exportar itinerario a PDF

**Historia de Usuario:** HU-019

### Actor

Usuario.

### Descripción

Permite descargar el itinerario completo en formato PDF para consultarlo sin conexión.

### Reglas de negocio

El PDF debe contener:

- Destino.
- Fechas.
- Vuelo.
- Alojamiento.
- Actividades.

### Criterios de aceptación

- Se genera un PDF descargable cuando existe la información requerida.
- Si supera 5 MB se comprime o se informa al usuario.
- Si falta información requerida no se genera el archivo.

---

# CU-020 — Monitorear precios de vuelos

**Historia de Usuario:** HU-020

### Actores

Usuario / API de Vuelos / Servicio de Correo.

### Descripción

Permite monitorear el precio de un vuelo registrado y enviar una alerta cuando disminuya significativamente.

### Regla de negocio

Una disminución de al menos **10 %** genera una notificación.

### Criterios de aceptación

- Si el precio baja al menos 10 %, se envía un correo.
- Si baja menos del 10 %, no se envía notificación.

---

# CU-021 — Invitar colaboradores al viaje

**Historia de Usuario:** HU-021

### Actores

Usuario / Servicio de Correo.

### Descripción

Permite al organizador invitar usuarios a participar en un viaje con diferentes niveles de permisos.

### Roles de colaboración

**Editor**

Puede modificar actividades.

**Reader**

Puede consultar información, pero no puede reordenar ni eliminar actividades.

### Reglas de negocio

- La invitación se realiza mediante correo.
- Se debe definir el rol del colaborador.
- El enlace tiene una vigencia máxima de 48 horas.

### Criterios de aceptación

- El organizador puede enviar una invitación.
- El Editor puede modificar actividades.
- El Reader no puede modificar ni eliminar actividades.
- Los enlaces vencidos son rechazados.

---

# CU-022 — Guardar un alojamiento

**Historia de Usuario:** HU-022

### Actor

Usuario / Google Maps API.

### Descripción

Permite guardar el alojamiento principal del itinerario.

### Reglas de negocio

- Solo puede existir un alojamiento principal por itinerario.
- Guardar uno nuevo reemplaza al anterior.

### Criterios de aceptación

- El alojamiento seleccionado muestra un marcador.
- Sus coordenadas se utilizan para calcular traslados.
- Si ya existe un alojamiento, el nuevo reemplaza al anterior.

---

# 3. 🏗️ Arquitectura y Diseño

## 3.1 Arquitectura General

SmartTrip Planner se plantea utilizando una arquitectura separada por capas, donde el frontend se comunica con el backend mediante servicios HTTP.

```text
                    ┌──────────────────────┐
                    │       USUARIO        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │       FRONTEND       │
                    │    React + Vite      │
                    └──────────┬───────────┘
                               │
                          HTTP / REST
                               │
                               ▼
                    ┌──────────────────────┐
                    │       BACKEND        │
                    │ Java + Spring Boot   │
                    └──────┬───────┬───────┘
                           │       │
              ┌────────────┘       └──────────────┐
              ▼                                   ▼
    ┌──────────────────┐              ┌────────────────────┐
    │    ORACLE DB     │              │ SERVICIOS EXTERNOS │
    │                  │              │                    │
    │ Usuarios         │              │ Google Maps API    │
    │ Viajes           │              │ API de Vuelos      │
    │ Itinerarios      │              │ Servicio de Correo │
    │ Actividades      │              │                    │
    │ Vuelos           │              └────────────────────┘
    │ Alojamiento      │
    │ Colaboradores    │
    └──────────────────┘