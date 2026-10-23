# Wiki del Proyecto — SmartTrip Planner

## Índice de Contenidos

1. [Visión General del Proyecto](#1-visión-general-del-proyecto)
2. [Gestión de Requerimientos](#2-gestión-de-requerimientos)
   - [2.1 Casos de Uso / Historias de Usuario](#21-casos-de-uso--historias-de-usuario)
3. [Arquitectura y Diseño](#3-arquitectura-y-diseño)
4. [Componentes y Tecnologías](#4-componentes-y-tecnologías)
   - [4.1 Frontend](#41-frontend)
   - [4.2 Backend](#42-backend)
   - [4.3 Base de Datos](#43-base-de-datos)
   - [4.4 Automatización](#44-automatización)
5. [Diagramas del Sistema](#5-diagramas-del-sistema)
6. [Modelo de Inteligencia Artificial](#6-modelo-de-inteligencia-artificial)
   - [6.1 Fuente de Datos](#61-fuente-de-datos)
   - [6.2 Librerías y Modelos](#62-librerías-y-modelos)
   - [6.3 Análisis Exploratorio de Datos (EDA)](#63-análisis-exploratorio-de-datos-eda)
   - [6.4 Métricas del Modelo](#64-métricas-del-modelo)
7. [DevOps y Automatización](#7-devops-y-automatización)
8. [Métricas de Calidad](#8-métricas-de-calidad)

---

# 1. Visión General del Proyecto

## SmartTrip Planner

SmartTrip Planner es una aplicación web desarrollada por el equipo Modo Avión, cuyo objetivo es facilitar la planificación de viajes mediante la centralización de información relacionada con vuelos, alojamiento, actividades, mapas, presupuesto e itinerarios.

La plataforma busca centralizar en un solo lugar la información necesaria para organizar un viaje, integrando diferentes servicios externos y teniendo en cuenta las preferencias proporcionadas por el usuario.

## El Problema

Planear un viaje suele ser un proceso fragmentado y poco organizado.

Actualmente, un usuario puede necesitar utilizar diferentes plataformas para completar una misma planificación:

- Una plataforma para consultar vuelos.
- Otra para buscar alojamiento.
- Google Maps para consultar ubicaciones y calcular distancias.
- Diferentes sitios web para buscar actividades.
- Hojas de cálculo o notas para controlar el presupuesto.
- Diferentes aplicaciones para guardar la información del viaje.

Esta fragmentación puede generar:

- Pérdida de tiempo.
- Fatiga de decisión.
- Información dispersa.
- Dificultad para organizar las actividades.
- Dificultad para controlar el presupuesto.
- Problemas para relacionar alojamiento, actividades y transporte.

## Objetivo del Sistema

El objetivo principal de SmartTrip Planner es centralizar la información necesaria para planear un viaje en una sola plataforma.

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

## Alcance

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

## Ideas Clave del Sistema

### 1. Itinerarios Inteligentes y Personalizados

La aplicación toma diferentes variables proporcionadas por el usuario:

- Intereses.
- Presupuesto.
- Fechas y duración del viaje.

Con base en estos datos, el sistema puede recomendar actividades y generar un itinerario teniendo en cuenta las restricciones definidas.

### 2. Integración Estratégica de APIs

SmartTrip Planner utiliza servicios externos para complementar las funcionalidades de mapas, vuelos y comunicación.

#### Google Maps API

Se utilizará para:

- Geolocalización.
- Visualización del mapa.
- Ubicación de lugares.
- Cálculo de rutas.
- Estimación de tiempos de traslado.
- Consulta de distancias.

#### API de Vuelos

Se utilizará para consultar:

- Opciones de vuelos.
- Origen y destino.
- Fechas.
- Horarios.
- Precios.

#### Servicio de Correo

Se utilizará para:

- Enviar invitaciones a colaboradores.
- Enviar notificaciones relacionadas con cambios de precios de vuelos.

### 3. Centralización de Información

La aplicación funciona como un panel de control unificado donde el usuario puede consultar:

- Su vuelo.
- Su alojamiento.
- Sus actividades.
- Su itinerario.
- Su presupuesto.
- Sus lugares de interés.
- Los tiempos de traslado.

### 4. Eficiencia en la Toma de Decisiones

Al relacionar la información del viaje, el sistema busca reducir la cantidad de decisiones que el usuario debe tomar manualmente.

Por ejemplo, al seleccionar un alojamiento, el sistema puede utilizar información geográfica para ayudar a determinar qué tan conveniente es su ubicación respecto a las actividades planeadas.

## Stakeholders

| Stakeholder | Interés / Participación |
|---|---|
| Usuarios viajeros | Utilizar la plataforma para planificar y gestionar sus viajes. |
| Equipo de desarrollo | Diseñar, desarrollar, probar y mantener el sistema. |
| Proveedores de APIs | Proporcionar servicios externos de mapas, vuelos y comunicación. |
| Docentes / equipo académico | Evaluar el proyecto y el cumplimiento de los objetivos del curso. |

---

# 2. Gestión de Requerimientos

La gestión de requerimientos de SmartTrip Planner se realiza mediante Historias de Usuario (HU) y su correspondiente representación mediante Casos de Uso (CU).

Las Historias de Usuario representan las necesidades funcionales desde la perspectiva del usuario, mientras que los Casos de Uso permiten representar las interacciones entre los actores y el sistema.

## 2.1 Casos de Uso / Historias de Usuario

### Actores

#### Usuario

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

#### Google Maps API

Servicio externo utilizado para:

- Consultar ubicaciones.
- Mostrar mapas.
- Calcular rutas.
- Obtener tiempos de traslado.
- Consultar distancias.

#### API de Vuelos

Servicio externo utilizado para:

- Consultar vuelos.
- Consultar precios.
- Obtener información de vuelos registrados.

#### Servicio de Correo

Servicio externo utilizado para:

- Enviar notificaciones de cambios de precios.
- Enviar invitaciones a colaboradores.

## Diagrama de Casos de Uso

El sistema se representa mediante 22 casos de uso, correspondientes a las 22 Historias de Usuario definidas para el proyecto.

Los casos de uso se encuentran organizados mediante los siguientes paquetes:

- Autenticación.
- Gestión del Viaje.
- Gestión del Itinerario.
- Actividades y Presupuesto.
- Alojamiento.
- Mapas y Ubicaciones.
- Vuelos.
- Colaboración.
- Panel.

### Diagrama

![alt](url)

## Trazabilidad entre Historias de Usuario y Casos de Uso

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

## CU-001 — Registrarse

**Historia de Usuario:** HU-001

**Actor:** Usuario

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

## CU-002 — Iniciar sesión

**Historia de Usuario:** HU-002

**Actor:** Usuario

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

## CU-003 — Crear un viaje

**Historia de Usuario:** HU-003

**Actor:** Usuario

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

## CU-004 — Visualizar el itinerario

**Historia de Usuario:** HU-004

**Actor:** Usuario

### Descripción

Permite visualizar la estructura del itinerario organizada según los días del viaje.

### Reglas de negocio

- El itinerario debe utilizar el rango de fechas del viaje.
- Las actividades pueden agregarse a días específicos.

### Criterios de aceptación

- Se genera una estructura por cada día del viaje.
- Al seleccionar un día se pueden agregar actividades.

---

## CU-005 — Filtrar actividades por fechas

**Historia de Usuario:** HU-005

**Actor:** Usuario

### Descripción

Permite mostrar únicamente actividades disponibles durante las fechas del viaje.

### Reglas de negocio

- Una actividad debe estar disponible en al menos uno de los días del viaje.
- Las actividades fuera del rango no deben mostrarse.

### Criterios de aceptación

- Se muestran actividades disponibles.
- Si no existen opciones, se informa al usuario.

---

## CU-006 — Recomendar actividades por intereses

**Historia de Usuario:** HU-006

**Actor:** Usuario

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

## CU-007 — Controlar presupuesto

**Historia de Usuario:** HU-007

**Actor:** Usuario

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

## CU-008 — Generar itinerario automáticamente

**Historia de Usuario:** HU-008

**Actor:** Usuario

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

## CU-009 — Consultar lugares en el mapa

**Historia de Usuario:** HU-009

**Actores:** Usuario / Google Maps API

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

## CU-010 — Calcular tiempos de traslado

**Historia de Usuario:** HU-010

**Actores:** Usuario / Google Maps API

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

## CU-011 — Buscar y seleccionar alojamiento

**Historia de Usuario:** HU-011

**Actores:** Usuario / Google Maps API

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

## CU-012 — Definir preferencias de viaje

**Historia de Usuario:** HU-012

**Actor:** Usuario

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

## CU-013 — Visualizar panel de control unificado

**Historia de Usuario:** HU-013

**Actor:** Usuario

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

## CU-014 — Consultar vuelos

**Historia de Usuario:** HU-014

**Actores:** Usuario / API de Vuelos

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

## CU-015 — Guardar y consultar itinerarios

**Historia de Usuario:** HU-015

**Actor:** Usuario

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

## CU-016 — Visualizar costo acumulado

**Historia de Usuario:** HU-016

**Actor:** Usuario

### Descripción

Permite visualizar el costo acumulado de vuelos, alojamiento y actividades.

### Reglas de negocio

El sistema calcula el porcentaje del presupuesto utilizado.

### Criterios de aceptación

- Se muestra el porcentaje gastado.
- Por debajo del 75 % se muestra un estado favorable.
- Por encima del 95 % se muestra un estado crítico.

---

## CU-017 — Reordenar actividades

**Historia de Usuario:** HU-017

**Actor:** Usuario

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

## CU-018 — Verificar conectividad del hotel

**Historia de Usuario:** HU-018

**Actores:** Usuario / Google Maps API

### Descripción

Permite visualizar gráficamente la distancia entre el alojamiento y las actividades.

### Criterios de aceptación

- Se muestra una línea entre el alojamiento y las actividades.
- Al pasar sobre la línea se muestra la distancia.
- Al desactivar la función desaparece la línea.

---

## CU-019 — Exportar itinerario a PDF

**Historia de Usuario:** HU-019

**Actor:** Usuario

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

## CU-020 — Monitorear precios de vuelos

**Historia de Usuario:** HU-020

**Actores:** Usuario / API de Vuelos / Servicio de Correo

### Descripción

Permite monitorear el precio de un vuelo registrado y enviar una alerta cuando disminuya significativamente.

### Regla de negocio

Una disminución de al menos 10 % genera una notificación.

### Criterios de aceptación

- Si el precio baja al menos 10 %, se envía un correo.
- Si baja menos del 10 %, no se envía notificación.

---

## CU-021 — Invitar colaboradores al viaje

**Historia de Usuario:** HU-021

**Actores:** Usuario / Servicio de Correo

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

## CU-022 — Guardar un alojamiento

**Historia de Usuario:** HU-022

**Actores:** Usuario / Google Maps API

### Descripción

Permite guardar el alojamiento principal del itinerario.

### Reglas de negocio

- Solo puede existir un alojamiento principal por itinerario.
- Guardar uno nuevo reemplaza al anterior.

### Criterios de aceptación

- El alojamiento seleccionado muestra un marcador.
- Sus coordenadas se utilizan para calcular traslados.
- Si ya existe un alojamiento, el nuevo reemplaza al anterior.

# 3. Arquitectura y Diseño

## 3.1. Estilo arquitectónico

SmartTrip Planner utiliza una arquitectura cliente-servidor organizada en capas, que permite separar las responsabilidades de la interfaz de usuario, la lógica de negocio, el acceso a los datos y la persistencia de la información.

La arquitectura contempla los siguientes componentes principales:

- **Frontend:** desarrollado con React 18 y Vite, permite la interacción entre los usuarios y la aplicación.
- **Controladores:** reciben las solicitudes del frontend y coordinan las operaciones del backend.
- **Servicios:** gestionan la lógica de negocio relacionada con las funcionalidades del sistema.
- **Repositorios:** permiten consultar y almacenar la información en la base de datos.
- **Modelo de entidades:** representa los objetos principales del sistema, como usuarios, viajes, actividades e itinerarios.
- **Base de datos:** Oracle Database almacena y relaciona la información del sistema.
- **Seguridad:** contempla los mecanismos necesarios para controlar el acceso a los recursos de la aplicación.

La comunicación entre el frontend y el backend se plantea mediante solicitudes HTTP e intercambio de información en formato JSON. El backend procesa las solicitudes y se comunica con Oracle Database para consultar o persistir la información correspondiente.

### Diagrama de arquitectura

<img width="1536" height="1024" alt="Arquitectura SmartTrip" src="https://github.com/user-attachments/assets/f2fcaf08-99f1-4051-95fa-c2035953996b" />

## 3.2. Justificación de la arquitectura

La arquitectura por capas permite organizar SmartTrip Planner de forma modular, facilitando su desarrollo, mantenimiento y evolución.

Su elección se justifica por los siguientes aspectos:

- **Separación de responsabilidades:** cada componente cumple una función específica.
- **Mantenibilidad:** facilita modificar una parte del sistema sin afectar necesariamente a las demás.
- **Reutilización:** permite compartir componentes y operaciones entre diferentes funcionalidades.
- **Organización del código:** facilita identificar dónde se reciben las solicitudes, dónde se procesa la información y dónde se almacenan los datos.
- **Integridad de la información:** Oracle Database permite establecer relaciones y restricciones para mantener la consistencia de los registros.
- **Trabajo colaborativo:** la separación entre frontend, backend y base de datos facilita la distribución de responsabilidades dentro del equipo.

## 3.3. Patrones de diseño

Para SmartTrip Planner se consideran tres patrones de diseño: **MVC, Factory Method y Observer**. Estos patrones permiten organizar las responsabilidades del software y definir formas estructuradas de interacción entre sus componentes.

### 3.3.1. MVC (Model-View-Controller)

MVC es un patrón arquitectónico que divide las responsabilidades de una aplicación en tres elementos:

- **Model:** representa los datos y las entidades del sistema.
- **View:** corresponde a la interfaz que permite la interacción con el usuario.
- **Controller:** recibe las solicitudes y coordina las operaciones correspondientes.

En SmartTrip Planner, MVC permite organizar la presentación de la información, la representación de los datos y el procesamiento de las solicitudes, favoreciendo la separación de responsabilidades.

### 3.3.2. Factory Method

Factory Method es un patrón creacional que permite delegar la creación de objetos a métodos especializados, evitando que el código cliente dependa directamente de una implementación concreta.

En SmartTrip Planner, el patrón se contempla para organizar la creación de objetos y facilitar la incorporación de diferentes implementaciones cuando sea necesario. Su aplicación específica se representa en el diagrama de patrones de diseño elaborado por el equipo.

### 3.3.3. Observer

Observer es un patrón de comportamiento que permite notificar a diferentes componentes cuando ocurre un cambio o evento relevante.

En SmartTrip Planner, este patrón se contempla para facilitar la comunicación entre componentes que necesitan reaccionar ante un mismo evento, reduciendo la dependencia directa entre ellos. Su aplicación específica se representa en el diagrama de patrones de diseño del sistema.

## 3.4. Separación de capas

La separación de capas permite comprender cómo se distribuyen las responsabilidades dentro de SmartTrip Planner.

| Capa | Responsabilidad |
|---|---|
| Presentación | Mostrar la interfaz y gestionar la interacción con el usuario. |
| Controladores | Recibir las solicitudes HTTP y coordinar las operaciones correspondientes. |
| Servicios | Organizar y ejecutar la lógica de negocio. |
| Repositorios | Gestionar el acceso a los datos persistidos. |
| Modelo y entidades | Representar la información y los objetos principales del sistema. |
| Seguridad | Contemplar los mecanismos de autenticación y control de acceso. |
| Persistencia | Almacenar y relacionar la información en Oracle Database. |

# 4. Implementación del Sistema

## 4.1. Frontend

El frontend de SmartTrip Planner constituye la capa de presentación y permite que los usuarios interactúen con las funcionalidades de planificación de viajes.

Está desarrollado con **React 18 y Vite**. Su estructura busca organizar los componentes de la interfaz y facilitar el mantenimiento y la evolución de la aplicación.

Entre sus responsabilidades principales se encuentran:

- Presentar las interfaces de usuario.
- Permitir el ingreso de información para configurar los viajes.
- Mostrar la información relacionada con destinos, actividades e itinerarios.
- Facilitar la navegación entre las funcionalidades de la aplicación.
- Presentar los resultados y la información obtenida desde el backend.

La interfaz se desarrolla de manera independiente de la lógica de negocio y de la persistencia de los datos, permitiendo que cada parte del sistema tenga responsabilidades diferenciadas.

## 4.2. Backend

El backend constituye la capa encargada de procesar las solicitudes y gestionar la lógica de negocio de SmartTrip Planner.

Se desarrolla con **Java, Spring Boot y Maven**. Su organización contempla componentes con responsabilidades específicas:

- **Controladores:** reciben y gestionan las solicitudes provenientes del frontend.
- **Servicios:** coordinan las operaciones y la lógica de negocio.
- **Repositorios:** gestionan las consultas y operaciones de acceso a los datos.
- **Entidades:** representan los objetos principales del sistema y su información.
- **Seguridad:** contempla los mecanismos relacionados con la protección de los recursos y el control de acceso.

Esta organización permite separar el procesamiento de las solicitudes del acceso a los datos y facilita el mantenimiento del código.

El backend se comunica con Oracle Database para consultar y almacenar la información necesaria para las funcionalidades del sistema.

## 4.3. Base de Datos

### 4.3.1. Tecnología utilizada

SmartTrip Planner utiliza **Oracle Database** como sistema de gestión de bases de datos relacionales. La administración y ejecución de las consultas se realiza mediante Oracle SQL Developer.

La base de datos permite almacenar y relacionar la información de usuarios, viajes, intereses, actividades, itinerarios, vuelos, alojamientos, colaboradores e invitaciones.

El modelo utiliza claves primarias, claves foráneas y restricciones de integridad para mantener la consistencia de los datos.

### 4.3.2. Tablas del modelo de datos

El modelo relacional está compuesto por las siguientes tablas:

| Tabla | Descripción |
|---|---|
| `USUARIO` | Almacena la información de los usuarios registrados. |
| `VIAJE` | Contiene los datos principales de cada viaje, como origen, destino, fechas y presupuesto. |
| `INTERES` | Registra los intereses que pueden asociarse con viajes y actividades. |
| `VIAJE_INTERES` | Relaciona los viajes con los intereses seleccionados. |
| `ACTIVIDAD` | Almacena la información de las actividades disponibles, incluyendo ubicación, descripción y costo. |
| `ACTIVIDAD_INTERES` | Relaciona las actividades con los intereses correspondientes. |
| `ITINERARIO` | Representa el itinerario asociado a un viaje. |
| `DIA_ITINERARIO` | Registra los días que componen un itinerario. |
| `ITINERARIO_ACTIVIDAD` | Relaciona las actividades con los días del itinerario y establece su orden. |
| `ALOJAMIENTO` | Almacena la información del alojamiento asociado a un itinerario. |
| `VUELO` | Registra información sobre los vuelos relacionados con un viaje. |
| `HISTORIAL_PRECIO_VUELO` | Permite almacenar registros históricos de los precios de los vuelos. |
| `COLABORADOR_VIAJE` | Registra los usuarios que colaboran en un viaje y sus roles. |
| `INVITACION` | Almacena las invitaciones para colaborar en un viaje, junto con sus roles, estados y fechas de expiración. |

### 4.3.3. Relaciones entre las tablas

Las principales relaciones del modelo son las siguientes:

- **USUARIO – VIAJE:** un usuario puede tener varios viajes. Cada viaje tiene un usuario propietario.
- **VIAJE – INTERES:** la relación muchos a muchos se implementa mediante `VIAJE_INTERES`.
- **ACTIVIDAD – INTERES:** la relación muchos a muchos se implementa mediante `ACTIVIDAD_INTERES`.
- **VIAJE – ITINERARIO:** cada viaje puede tener como máximo un itinerario.
- **ITINERARIO – DIA_ITINERARIO:** un itinerario puede estar compuesto por varios días.
- **DIA_ITINERARIO – ACTIVIDAD:** la relación se implementa mediante `ITINERARIO_ACTIVIDAD`, que permite establecer el orden de las actividades de cada día.
- **ITINERARIO – ALOJAMIENTO:** cada itinerario puede tener como máximo un alojamiento.
- **VIAJE – VUELO:** un viaje puede tener varios vuelos asociados.
- **VUELO – HISTORIAL_PRECIO_VUELO:** un vuelo puede tener varios registros históricos de precios.
- **VIAJE – USUARIO:** la relación de colaboración se implementa mediante `COLABORADOR_VIAJE`, que permite registrar usuarios adicionales y sus permisos de lectura o edición.
- **VIAJE – INVITACION:** un viaje puede tener varias invitaciones para incorporar colaboradores.

### 4.3.4. Restricciones de integridad

El modelo incorpora restricciones para preservar la consistencia de los datos.

- **Claves primarias (`PRIMARY KEY`):** identifican de forma única los registros de las tablas.
- **Claves foráneas (`FOREIGN KEY`):** mantienen la integridad referencial entre las tablas relacionadas.
- **Restricciones de unicidad (`UNIQUE`):** evitan duplicados en campos y combinaciones específicas.
- **Restricciones de validación (`CHECK`):** limitan los valores permitidos en determinados atributos.
- **Valores predeterminados (`DEFAULT`):** asignan valores iniciales a ciertos campos.

Entre las reglas definidas en el script se encuentran:

- El correo del usuario debe ser único.
- El nombre de cada interés debe ser único.
- La fecha de finalización de un viaje no puede ser anterior a su fecha de inicio.
- El presupuesto de un viaje no puede ser negativo cuando se especifica.
- Los costos de las actividades y los precios de los vuelos no pueden ser negativos cuando se proporcionan.
- El orden de las actividades dentro de un día debe ser mayor que cero.
- Los roles de colaboración e invitación deben corresponder a `EDITOR` o `READER`.
- El estado de una invitación debe pertenecer a los valores permitidos: `PENDIENTE`, `ACEPTADA`, `RECHAZADA` o `EXPIRADA`.
- El precio registrado en el historial de vuelos no puede ser negativo.
- La fecha de llegada de un vuelo, cuando se especifica, no puede ser anterior a la fecha de salida.

Estas restricciones ayudan a mantener la integridad de la información desde la propia base de datos, complementando las validaciones que puedan realizarse en el backend.

### 4.3.5. Consideraciones del modelo

El esquema actual establece algunas restricciones que deben tenerse en cuenta durante el desarrollo:

- Cada viaje puede tener como máximo un itinerario.
- Cada itinerario puede tener como máximo un alojamiento.
- La clave primaria de `ITINERARIO_ACTIVIDAD` impide registrar dos veces la misma actividad para un mismo día.
- `HISTORIAL_PRECIO_VUELO` permite almacenar varios registros de precio para un vuelo, pero la actualización automática del historial requiere lógica adicional.
- `INVITACION` permite almacenar las invitaciones y sus estados, pero su envío y procesamiento dependen de la implementación del backend.
- `COLABORADOR_VIAJE` registra los roles de los colaboradores, pero la aplicación debe comprobar los permisos al ejecutar las operaciones correspondientes.

Estas consideraciones permiten distinguir las reglas definidas directamente en la base de datos de las funcionalidades que requieren procesamiento adicional en la aplicación.

### 4.3.6. Diagrama del modelo de datos

El diagrama entidad-relación representa las tablas de Oracle Database, sus atributos principales, las claves primarias y foráneas y las relaciones que permiten organizar la información de usuarios, viajes, intereses, actividades, itinerarios, vuelos, alojamientos y colaboradores.

**Imagen del diagrama entidad relacion:**

<img width="1574" height="845" alt="ModeloBD_ENTIDAD" src="https://github.com/user-attachments/assets/9fc0dce3-ee03-4b9c-a18a-bfdfcaf8bb0d" />

<img width="1564" height="795" alt="MODELOBD_RELACION" src="https://github.com/user-attachments/assets/5192b87d-e1aa-4878-9367-d38764b73851" />


# 5. Diagramas del Sistema

En esta sección se presentan los diagramas elaborados para representar la estructura, las interacciones y los procesos de SmartTrip Planner.

Cada diagrama describe una perspectiva diferente del sistema y permite comprender cómo se organizan sus componentes, cómo se comunican entre sí y cómo se desarrollan las operaciones principales de planificación de viajes.

## 5.1. Diagrama de clases

El diagrama de clases representa la estructura estática de SmartTrip Planner. Identifica las clases del sistema, sus atributos, métodos y relaciones.

Permite comprender cómo se modelan los elementos del dominio y cómo se relacionan los objetos necesarios para gestionar usuarios, viajes, actividades e itinerarios.

**Imagen del diagrama de clases:**

<img width="2087" height="799" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/60008f7a-9809-4e8f-af06-a90a5cdecb5f" />

## 5.2. Diagrama de componentes

El diagrama de componentes representa la organización de los principales módulos de SmartTrip Planner y las relaciones entre ellos.

Permite visualizar la distribución de responsabilidades entre el frontend desarrollado con React, los controladores y servicios del backend, los repositorios, el modelo de entidades y los componentes de seguridad. También muestra las conexiones que permiten el intercambio de información entre las diferentes partes del sistema.

**Imagen del diagrama de componentes:**

<img width="1600" height="613" alt="Diagrama de componentes" src="https://github.com/user-attachments/assets/1c7790b9-d6b8-4389-abe7-954db87d431e" />


## 5.3. Diagrama de despliegue

El diagrama de despliegue representa la distribución de los elementos de software en los entornos donde se ejecuta SmartTrip Planner.

Permite identificar los nodos de ejecución, los componentes alojados en ellos y las conexiones necesarias para la comunicación entre el frontend, el backend, Oracle Database y los servicios externos contemplados en el proyecto.

Su objetivo es mostrar cómo se organizan los elementos tecnológicos necesarios para ejecutar la aplicación.

**Imagen del diagrama de despliegue:**

<img width="1600" height="925" alt="DiagramaDespliegue" src="https://github.com/user-attachments/assets/1e0a8772-8c20-47ad-86ab-f26a22e03b46" />


## 5.4. Diagrama de procesos

El diagrama de procesos describe el flujo general de actividades que permite planificar un viaje mediante SmartTrip Planner.

Representa las acciones del usuario y las tareas ejecutadas por el sistema, desde el acceso a la aplicación y la configuración del viaje hasta la selección de actividades, la consulta de opciones complementarias y la generación, revisión y guardado del itinerario.

También permite identificar las decisiones que modifican el flujo y las actividades que deben completarse para construir un plan de viaje de acuerdo con las preferencias y el presupuesto del usuario.

**Imagen del diagrama de procesos:**

<img width="1688" height="565" alt="Parte 1 diagrama de procesos" src="https://github.com/user-attachments/assets/24fd7b4b-75ae-42b6-a2ae-313f8689c300" />

<img width="1424" height="542" alt="Parte2_DiagramadeProcesos" src="https://github.com/user-attachments/assets/7298a3f5-18a5-4ced-bd87-8ccec19ce150" />

## 5.5. Diagrama de secuencia

El diagrama de secuencia representa las interacciones entre los actores y los componentes de SmartTrip Planner a lo largo del tiempo.

Mediante mensajes ordenados, muestra cómo se comunican los elementos para ejecutar una funcionalidad, incluyendo las solicitudes realizadas, las respuestas recibidas y el orden de las operaciones.

En el contexto de la arquitectura del proyecto, permite comprender cómo una solicitud puede pasar desde el frontend hacia un controlador, continuar hacia los servicios y repositorios correspondientes y producir una respuesta que finalmente se presenta al usuario.

La descripción específica corresponde a la funcionalidad representada en el diagrama elaborado por el equipo.

**Imagen del diagrama de Secuencia:**

<img width="2464" height="7292" alt="parte1_autenticacion_a_presupuesto jpg" src="https://github.com/user-attachments/assets/055e4411-98e4-4f2f-b919-450973cdfaad" />

<img width="2464" height="4947" alt="parte2_mapas_a_panel jpg" src="https://github.com/user-attachments/assets/8c5a78fd-ba51-41c8-9c3f-06a3c816cb38" />







