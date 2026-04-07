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
A continuación se identifican los actores que interactúan directa o indirectamente con el sistema Portal de Autoservicio Institucional USM:

- **Estudiante**  
  Usuario principal del sistema. Accede al portal para gestionar su información personal, realizar el proceso de matrícula, consultar su estado de cuenta y efectuar pagos en línea.

- **Exalumno**  
  Usuario que ya no mantiene una relación académica activa, pero que puede acceder al sistema para consultar información o realizar trámites habilitados.

- **Sistema de Autenticación Institucional**  
  Servicio encargado de validar las credenciales de los usuarios y permitir el acceso seguro al sistema.

- **Sistema de Pagos Externo (Webpay u otro)**  
  Plataforma externa que procesa las transacciones de pago realizadas por el usuario dentro del portal.

- **Entidad Financiera / Banco**  
  Institución que participa en la validación y ejecución de la transacción de pago iniciada por el usuario.

- **Sistema de Correo Electrónico**  
  Servicio utilizado para enviar notificaciones y comprobantes al usuario, como confirmaciones de pago u otros avisos relevantes.

- **Área Administrativa / Financiera USM**  
  Actor organizacional responsable de la gestión de cargos, aranceles, estados de cuenta y validaciones administrativas que el sistema presenta al usuario.

- **Mesa de Servicios / Soporte Técnico**  
  Encargada de asistir a los usuarios ante problemas de acceso, errores en el sistema o consultas relacionadas con su funcionamiento.
# Diagrama de contexto

# Modelo de dominio