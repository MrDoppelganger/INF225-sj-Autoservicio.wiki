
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