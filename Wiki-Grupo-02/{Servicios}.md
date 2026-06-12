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