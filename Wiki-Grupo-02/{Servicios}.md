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
    "rut": "20123456-7",
    "password": "miPassword123"
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "user": {
      "id": 101,
      "nombre": "Andrés Silva",
      "perfil": "Estudiante Regular"
    }
  }
  ```

---

## 2. Escenario: Gestión de Información Personal y Bancaria
**Contexto:** El estudiante revisa su información institucional y actualiza sus datos bancarios para futuros reembolsos.

### Obtener Información Personal
- **Archivo Frontend:** `InformacionPersonal.tsx`
- **Llamada a la API:** `GET /api/usuario/info/:userId`
- **Explicación y Uso:** Se ejecuta automáticamente al cargar la vista. Solicita los datos académicos y de contacto del usuario activo para renderizar el panel principal.
- **Response:**
  ```json
  {
    "nombre": "Andrés Silva",
    "rut": "20.123.456-7",
    "carrera": "Ingeniería Civil Informática",
    "email": "andres.silva@alumnos.usm.cl"
  }
  ```

### Obtener Datos Bancarios
- **Archivo Frontend:** `PerfilBancario.tsx`
- **Llamada a la API:** `GET /api/perfil/bancario/:userId`
- **Explicación y Uso:** Consumido al renderizar la sección bancaria para verificar si el alumno ya tiene una cuenta registrada y precargarla en la interfaz.
- **Response (Si existen datos):**
  ```json
  {
    "banco": "Banco Estado",
    "tipo_cuenta": "Cuenta RUT",
    "numero_cuenta": "20123456",
    "rut_titular": "20123456-7"
  }
  ```

### Actualizar Datos Bancarios
- **Archivo Frontend:** `PerfilBancario.tsx`
- **Llamada a la API:** `PUT /api/perfil/bancario/:userId`
- **Explicación y Uso:** Se utiliza cuando el estudiante envía el formulario con datos nuevos o editados. Persiste la información en PostgreSQL.
- **Request:**
  ```json
  {
    "banco": "Banco de Chile",
    "tipo_cuenta": "Cuenta Corriente",
    "numero_cuenta": "987654321",
    "rut_titular": "20123456-7"
  }
  ```

---

## 3. Escenario: Flexibilidad en el Pago de Aranceles
**Contexto:** El estudiante visualiza su deuda neta (arancel menos beneficios), revisa su historial y realiza abonos personalizados.

### Cargar Estado de Cuenta
- **Archivo Frontend:** `PagoArancel.tsx`
- **Llamada a la API:** `GET /api/finanzas/:userId`
- **Explicación y Uso:** Extrae los totales financieros al montar el componente para renderizar las tarjetas de Arancel Bruto, Beneficios Validados y el Saldo Neto a pagar.
- **Response:**
  ```json
  {
    "arancel_bruto": 4800000,
    "beneficios_validados": 2300000,
    "saldo_neto": 2500000
  }
  ```

### Ver Historial de Transacciones
- **Archivo Frontend:** `PagoArancel.tsx`
- **Llamada a la API:** `GET /api/finanzas/historial/:userId`
- **Explicación y Uso:** Se gatilla al abrir el modal de auditoría. Obtiene el registro histórico de pagos del estudiante.
- **Response:**
  ```json
  [
    {
      "fecha": "2026-03-15T14:30:00.000Z",
      "monto": 250000,
      "mes_referencia": "Marzo"
    }
  ]
  ```

### Procesar Nuevo Pago
- **Archivo Frontend:** `PagoArancel.tsx`
- **Llamada a la API:** `POST /api/finanzas/pago`
- **Explicación y Uso:** Ejecutado cuando el estudiante confirma un abono. Envía el monto al backend para actualizar el saldo deudor y retornar la confirmación.
- **Request:**
  ```json
  {
    "userId": 101,
    "monto": 150000,
    "mes_referencia": null
  }
  ```
- **Response:**
  ```json
  {
    "success": true,
    "message": "Pago procesado exitosamente.",
    "nuevo_saldo_neto": 2350000
  }
  ```
