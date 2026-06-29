# Credit Check API

## Descripción

Credit Check API es una API REST documentada utilizando OpenAPI 3.1 para la gestión de empresas, cuentas y verificaciones de crédito de BigCo Inc.

El proyecto fue desarrollado siguiendo el enfoque **API First**, donde primero se define el contrato de la API mediante OpenAPI y posteriormente puede implementarse el backend correspondiente.

La API permite:

* Gestión de empresas
* Gestión de cuentas
* Registro de actividades
* Verificación de crédito
* Consulta de historial de verificaciones
* Protección de endpoints mediante autenticación por token

---

## Objetivo del Proyecto

El objetivo de esta API es permitir a BigCo Inc. administrar información de empresas y cuentas, realizar verificaciones de crédito y consultar el historial de evaluaciones realizadas.

La documentación fue generada utilizando OpenAPI 3.1 y visualizada mediante Swagger UI para facilitar el consumo y entendimiento de los servicios.

---

## Tecnologías Utilizadas

* OpenAPI 3.1
* Swagger UI
* YAML
* IntelliJ IDEA Community Edition

---

## Arquitectura API First

Este proyecto fue diseñado siguiendo la metodología API First.

Primero se definieron:

* Endpoints
* Métodos HTTP
* Modelos de datos
* Esquemas de seguridad
* Ejemplos de solicitudes y respuestas

Posteriormente la documentación fue visualizada mediante Swagger UI.

---

## Seguridad

Todos los endpoints están protegidos mediante autenticación Bearer Token.

### Esquema de Seguridad

```yaml
security:
  - BearerAuth: []
```

### Security Scheme

```yaml
BearerAuth:
  type: http
  scheme: bearer
  bearerFormat: JWT
```

### Token de Prueba

```text
BigCo-Token-2026
```

### Header Utilizado

```http
Authorization: Bearer BigCo-Token-2026
```

La implementación presentada corresponde a una simulación de autenticación mediante token estático con fines académicos.

En un entorno productivo este token sería generado por un servicio de autenticación basado en JWT.

---

## Endpoints Principales

### Empresa

* GET /empresa
* POST /empresa
* GET /empresa/{id}
* PUT /empresa/{id}
* DELETE /empresa/{id}

### Cuenta

* GET /cuenta
* POST /cuenta
* GET /cuenta/{id}
* PUT /cuenta/{id}
* DELETE /cuenta/{id}

### Actividad

* GET /actividad
* POST /actividad

### Verificación de Crédito

* POST /verificarCredito

### Historial

* GET /historial/{nombreEmpresa}

---

## Modelos Principales

### Empresa

Representa una empresa registrada en BigCo Inc.

Campos principales:

* id
* nombreEmpresa
* direccionCalle
* ciudad
* estadoProvincia
* pais
* telefono
* correoElectronico

### Cuenta

Representa una cuenta asociada a una empresa.

Campos principales:

* id
* empresaId
* division
* limiteGasto
* porcentajeDescuento

### Actividad

Representa actividades asociadas a empresas o cuentas.

Campos principales:

* id
* empresaId
* cuentaId
* tipoActividad
* fechaProgramada
* estado

### Historial de Verificación

Registra las verificaciones de crédito realizadas.

Campos principales:

* identificador
* nombreEmpresa
* fechaSolicitada
* calificacion

---

## Ejemplo de Solicitud

### POST /verificarCredito

```json
{
  "nombreEmpresa": "Constructora Sol S.A."
}
```

---

## Ejemplo de Respuesta

```json
{
  "nombreEmpresa": "Constructora Sol S.A.",
  "calificacion": 8,
  "limiteGastoSugerido": 12000,
  "porcentajeDescuentoSugerido": 10,
  "observacion": "Empresa con buen historial interno."
}
```

---

## Pruebas Realizadas

Las pruebas fueron ejecutadas desde Swagger UI.

Se verificó:

* Visualización correcta de endpoints
* Definición de modelos de datos
* Configuración de Bearer Authentication
* Inclusión automática del header Authorization
* Generación de solicitudes desde Swagger UI

Debido a que el proyecto corresponde a la etapa de diseño y documentación OpenAPI, no se implementó un backend funcional. Por este motivo las solicitudes ejecutadas desde Swagger UI pueden devolver errores de conexión al no existir un servicio real escuchando en el puerto configurado.

---

## Autor

**Gustavo Acosta**

Tarea 2 – Documentación de API y Seguridad

Universidad – 2026
