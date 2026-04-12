# Objetivos y criterios de éxito
### Objetivos del sistema

El Portal de Autoservicio Institucional USM tiene como objetivo principal permitir que los usuarios (estudiantes) gestionen de manera autónoma su información personal, académica y financiera dentro de la UTFSM.

A partir de las funcionalidades visibles en el sistema (Información Personal, Matrícula, Pago en Línea, Estado de Cuenta y Servicios), se definen los siguientes objetivos:

1. Gestionar información personal del usuario, permitiendo visualizar y actualizar datos relevantes como correos electrónicos y credenciales de acceso.
2. Facilitar el proceso de matrícula, permitiendo al estudiante acceder y completar su inscripción académica.
3. Permitir el pago en línea de obligaciones financieras, integrando servicios externos de pago para la cancelación de aranceles u otros cargos.
4. Proporcionar visibilidad del estado financiero, mostrando saldos, cargos y movimientos asociados al usuario.
5. Centralizar servicios institucionales en una sola plataforma, reduciendo la necesidad de interacción presencial.
6. Permitir la autogestión segura de la cuenta, incluyendo cambio de contraseña y administración de datos de contacto.
7. Mejorar la eficiencia operativa institucional, disminuyendo la carga administrativa mediante automatización de procesos.

### Criterios de éxito
Se considerará que el sistema cumple sus objetivos cuando se verifiquen las siguientes condiciones:

- El sistema permite al usuario **autenticarse correctamente**, garantizando acceso únicamente a usuarios válidos según su tipo de cuenta.

- El usuario puede **visualizar su información personal registrada** (por ejemplo, correos electrónicos) de manera completa y consistente.

- El sistema permite al usuario **actualizar su información de contacto**, asegurando la persistencia y correcta visualización de los cambios realizados.

- El usuario puede **modificar su contraseña** mediante un mecanismo seguro, validando correctamente las credenciales actuales y las nuevas.

- El usuario puede **acceder al módulo de matrícula** y completar el proceso sin errores, con confirmación clara del estado de la operación.

- El sistema permite al usuario **consultar su estado de cuenta**, incluyendo cargos, saldos y detalles asociados, de forma clara y actualizada.

- El usuario puede **seleccionar y pagar cargos pendientes** mediante el módulo de pago en línea, completando exitosamente la transacción.

- El sistema **registra y refleja correctamente los pagos realizados**, actualizando el estado de cuenta en concordancia con la transacción.

- El sistema mantiene una **navegación fluida y tiempos de respuesta adecuados**, sin interrupciones durante el uso de sus funcionalidades principales.

- El sistema garantiza la **integridad y confidencialidad de la información del usuario**, especialmente en operaciones relacionadas con datos personales y transacciones financieras.

# Actores relevantes

Los actores que interactúan de forma directa con el sistema **Portal de Autoservicio Institucional USM** son los siguientes:

- **Usuario**  
  Actor principal del sistema (estudiante o exalumno). Interactúa con el portal para autenticarse, consultar información personal, revisar su estado de cuenta, seleccionar cargos y realizar pagos en línea.

- **Pasarela de pagos (Webpay/Transbank)**  
  Sistema externo encargado de procesar las transacciones de pago iniciadas por el usuario. Recibe solicitudes de pago desde el sistema y retorna el resultado de la transacción (éxito o rechazo).

- **Servicio de correos institucional**  
  Servicio externo utilizado para el envío de notificaciones y comprobantes al usuario, especialmente asociados a pagos u otras operaciones relevantes.

- **Dirección General de Sistemas de Gestión**  
  Actor organizacional responsable de proveer y mantener la información administrativa del sistema, como cargos, estado de cuenta y actualizaciones asociadas a los usuarios.
# Diagrama de contexto
![WhatsApp_Image_2026-04-07_at_15.56.35](uploads/eaeb149e9f355691f5179a3f0c28f2e4/WhatsApp_Image_2026-04-07_at_15.56.35.jpeg)
# Modelo de dominio![Modelado_de_objetos_de_dominio](uploads/f901e80464f460e0daad68006424054b/Modelado_de_objetos_de_dominio.png)