---
title: Servicios
---








# Servicios

Esta sección documentamos la forma en que se utilizará la API de Node.js en el contexto de los escenarios relevantes identificados en la realización del prototipo.

---

## 1. Escenario: Autenticación de Usuarios
**Contexto:** El usuario ingresa sus credenciales para acceder a los módulos de autoservicio correspondientes a su perfil.

- **Archivo Frontend:** `Login.tsx`
- **Llamada a la API:** `POST /api/login`
- **Explicación y Uso:** Se ejecuta al presionar "Ingresar". El frontend envía el RUT y la contraseña. El backend valida contra PostgreSQL, determina el perfil (Estudiante Regular, etc.) y devuelve los datos para autorizar y redirigir al Dashboard.
- **Request:**
  ```json
  {
    "rut": "12345678-9",
    "password": "1234"
  }

```

* **Response:**
```json
{
  "success": true,
  "user": {
    "id": 1,
    "rut": "12345678-9",
    "perfil": "Estudiante Regular",
    "nombre": "Estudiante Prueba",
    "situacion_academica": "Regular"
  }
}

```



---

## 2. Escenario: Gestión de Información Personal y Bancaria

**Contexto:** El estudiante revisa su información institucional y actualiza sus datos bancarios para futuros reembolsos.

### Obtener Información Personal

* **Archivo Frontend:** `InformacionPersonal.tsx`
* **Llamada a la API:** `GET /api/usuario/info/:id`
* **Explicación y Uso:** Se ejecuta automáticamente al cargar la vista. Solicita los datos académicos y de contacto del usuario activo para renderizar el panel principal.
* **Response:**
```json
{
  "rut": "12345678-9",
  "nombre": "Estudiante Prueba",
  "perfil": "Estudiante Regular",
  "carrera": "Ingeniería Civil Informática",
  "situacion_academica": "Regular",
  "email": "estudiante.prueba@usm.cl",
  "email_personal": "personal@gmail.com",
  "email_apoderado": "apoderado@gmail.com",
  "telefono": "+56 9 1234 5678",
  "direccion": "Av. España 1680, Valparaíso"
}

```



### Obtener Datos Bancarios

* **Archivo Frontend:** `PerfilBancario.tsx`
* **Llamada a la API:** `GET /api/perfil/bancario/:id_estudiante`
* **Explicación y Uso:** Consumido al renderizar la sección bancaria para verificar si el alumno ya tiene una cuenta registrada y precargarla en la interfaz.
* **Response (Si existen datos):**
```json
{
  "banco": "Banco Estado",
  "tipo_cuenta": "Cuenta RUT",
  "numero_cuenta": "12345678",
  "rut_titular": "12345678-9"
}

```



### Actualizar Datos Bancarios

* **Archivo Frontend:** `PerfilBancario.tsx`
* **Llamada a la API:** `PUT /api/perfil/bancario/:id_estudiante`
* **Explicación y Uso:** Se utiliza cuando el estudiante envía el formulario con datos nuevos o editados. Persiste la información en PostgreSQL.
* **Request:**
```json
{
  "banco": "Banco de Chile",
  "tipo_cuenta": "Cuenta Corriente",
  "numero_cuenta": "987654321",
  "rut_titular": "12345678-9"
}

```


* **Response:**
```json
{
  "success": true,
  "message": "Datos actualizados."
}

```



---

## 3. Escenario: Flexibilidad en el Pago de Aranceles

**Contexto:** El estudiante visualiza su deuda neta (arancel menos beneficios), revisa su historial y realiza abonos personalizados.

### Cargar Estado de Cuenta

* **Archivo Frontend:** `PagoArancel.tsx`
* **Llamada a la API:** `GET /api/finanzas/:id_estudiante`
* **Explicación y Uso:** Extrae los totales financieros al montar el componente para renderizar las tarjetas de Arancel Bruto, Beneficios Validados y el Saldo Neto a pagar.
* **Response:**
```json
{
  "arancel_bruto": "3500000.00",
  "beneficios_validados": "1500000.00",
  "saldo_neto": "2000000.00"
}

```



### Ver Historial de Transacciones

* **Archivo Frontend:** `PagoArancel.tsx`
* **Llamada a la API:** `GET /api/finanzas/historial/:id_estudiante`
* **Explicación y Uso:** Se gatilla al abrir el modal de auditoría. Obtiene el registro histórico de pagos del estudiante.
* **Response:**
```json
[
  {
    "monto": "500000.00",
    "fecha": "2026-06-12T14:30:00.000Z"
  }
]

```



### Procesar Nuevo Pago

* **Archivo Frontend:** `PagoArancel.tsx`
* **Llamada a la API:** `POST /api/finanzas/pago`
* **Explicación y Uso:** Ejecutado cuando el estudiante confirma un abono. Envía el monto al backend para actualizar el saldo deudor y retornar la confirmación.
* **Request:**
```json
{
  "id_estudiante": 1,
  "monto_abono": 150000,
  "mes_referencia": "Marzo-Julio"
}

```


* **Response:**
```json
{
  "success": true
}




```

---

## 4. Escenario: Obtención de Certificados Académicos

**Contexto:** El usuario (que puede ser Estudiante Regular o Exalumno) ingresa al módulo de certificados para solicitar y descargar documentación oficial. La interfaz se adapta dinámicamente, habilitando o deshabilitando opciones (como el Certificado de Título) dependiendo de si el usuario mantiene deudas o si ya está titulado, lo cual se verifica en la carga inicial de su perfil en el Dashboard.

#### Filtrado y Validación de Perfil (Propagación de Estado)
* **Archivo Frontend:** `Dashboard.tsx` -> `ObtenerCertificados.tsx`
* **Llamada a la API:** Depende de los datos obtenidos previamente en el Login (`POST /api/login`) o al cargar la vista principal (`GET /api/usuario/info/:id`).
* **Explicación y Uso:** El componente `ObtenerCertificados.tsx` no hace una llamada a la base de datos por sí mismo para saber quién es el usuario. En su lugar, el `Dashboard.tsx` le inyecta (mediante *props*) el objeto `user` completo.
* **Lógica de Negocio Aplicada:**
  * Si `user.perfil === 'Estudiante Regular'`, se muestran los certificados de Alumno Regular, Matrícula y Concentración de Notas.
  * Si `user.perfil === 'Exalumno'`, se habilita la Concentración de Notas y Asignaturas Aprobadas.
  * Si `user.perfil === 'Exalumno'` **y además** `user.situacion_academica === 'Titulado'`, el sistema inyecta a la lista el **"Certificado de Título"**. Si es 'Retirado' (se fue con deudas), esta opción se bloquea y se despliega una alerta visual amarilla en pantalla.

#### Simulación de Solicitud de Certificado
* **Archivo Frontend:** `ObtenerCertificados.tsx`
* **Acción:** Clic en el botón "Solicitar" de la tabla.
* **Explicación y Uso:** Para el prototipo (Hito 4), al presionar solicitar en el Certificado de Título (ID 4), se maneja el evento mediante un estado local en React (`useState`) que despliega un modal o Pop-up indicando que el documento ha sido solicitado correctamente y está listo para su descarga. Para otros certificados, se arroja una alerta de "próximamente". 

*(Nota: En una fase posterior de desarrollo, este botón gatillaría un endpoint transaccional como `POST /api/certificados/solicitar` que generaría el PDF en el servidor).*


---

## 5. Escenario: Bandeja Centralizada de Gestión de Consultas
**Contexto:** El usuario con rol de Administrador accede a un panel exclusivo de gestión para visualizar, priorizar y atender las solicitudes o problemas reportados por los estudiantes. El sistema filtra las consultas activas y cruza la información con los datos de contacto del alumno.

#### Obtener Listado de Consultas Pendientes
* **Archivo Frontend:** `BandejaConsultas.tsx`
* **Llamada a la API:** `GET /api/admin/consultas/pendientes`
* **Explicación y Uso:** Se ejecuta automáticamente al cargar (montar) la vista de la bandeja. El backend realiza una consulta a PostgreSQL uniendo (`JOIN`) las tablas `consultas` y `usuarios` para extraer el nombre y correo institucional del solicitante. Aplica un filtro para traer únicamente aquellas con estado "Pendiente" y las ordena cronológicamente de la más antigua a la más reciente (`ORDER BY fecha ASC`) para facilitar su priorización.

* **Response:**
```json
[
  {
    "id": 1,
    "fecha": "2026-06-10T13:15:00.000Z",
    "asunto": "Problema carga de notas",
    "mensaje": "Hola, no puedo visualizar mis calificaciones en Aula desde SIGA.",
    "nombre": "Estudiante Prueba",
    "correo_institucional": "estudiante.prueba@usm.cl"
  },
  {
    "id": 2,
    "fecha": "2026-06-11T18:30:00.000Z",
    "asunto": "Desfase validación CAE",
    "mensaje": "Estimados, ingresé mi pagaré del CAE pero mi saldo neto no disminuye.",
    "nombre": "Estudiante Prueba",
    "correo_institucional": "estudiante.prueba@usm.cl"
  }
]



```

---
## 6. Escenario: Centro de Soporte y Autogestión de Inconvenientes (Estudiante)
**Contexto** El usuario (Alumno o Exalumno) accede a su perfil personal para enviar consultas o reportar problemas técnicos/administrativos a través del portal, y posteriormente revisa el estado y respuestas de sus requerimientos.

#### Crear Nueva Consulta (Ticket)

* **Archivo Frontend:** `InformacionPersonal.tsx`
* **Llamada a la API:** `POST /api/consultas`
* **Explicación y Uso:** Se gatilla cuando el estudiante completa los campos de "Asunto" y "Mensaje" en el Centro de Soporte. El backend inserta el nuevo registro en la base de datos con el estado inicial "Pendiente" y retorna el ID generado (Ticket ID) para mostrárselo al usuario como comprobante.

* **Request:**

```json
[
  {
    "id_usuario": 1,
    "asunto": "Consulta sobre certificados",
    "mensaje": "Necesito saber cuándo estará disponible el certificado de alumno regular."
  }
]
```




* **Response:**
```json
[
  {
   "success": true,
   "id_consulta": 3
  }
]
```


#### Ver Historial de Mis Consultas
* **Archivo Frontend:** `InformacionPersonal.tsx`
* **Llamada a la API:** `GET /api/consultas/:id_usuario`
* **Explicación y Uso:** Ejecutado al hacer clic en "Ver Mis Consultas". El sistema consulta la base de datos buscando todos los tickets asociados al ID del estudiante activo, trayendo el historial completo con sus estados actuales ("Pendiente" o "Respondida") ordenados desde el más reciente al más antiguo.

* **Response:**
```json
[
  {
    "id": 3,
    "fecha": "2026-06-25T10:00:00.000Z",
    "asunto": "Consulta sobre certificados",
    "estado": "Respondida",
    "respuesta": "Estará disponible a partir de la próxima semana."
  },
  {
    "id": 1,
    "fecha": "2026-06-10T13:15:00.000Z",
    "asunto": "Problema carga de notas",
    "estado": "Pendiente",
    "respuesta": null
  }
]
```