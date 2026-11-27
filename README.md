# Descripción del flujo completo del pago de la reserva

## Contexto general

Este microservicio (MS) permite realizar el pago a través de Mercado Pago de reservas consumidas del MS Reservation, incluyendo el cálculo de recargos por devolución de auto tardía.

Se integra un microservicio de reservas con un microservicio de pagos mediante llamadas HTTP entre ellos y la API de Mercado Pago Checkout Pro para gestionar el pago.

### 1. Creación de la preferencia de pago (Checkout Pro de Mercado Pago)

Cuando se obtiene una reserva, el MS de pagos la consume desde el MS de reservas y genera un link de pago en Mercado Pago.

Para ello, `MercadoPagoService` crea una preferencia con los siguientes datos:

- Título y monto base.
- Una propiedad `ExternalReference` serializada en JSON que contiene:
  - `PaymentId`: identificador local del pago.
  - `LateFee`: posible recargo por devolución tardía.
- URLs de retorno (`BackUrls`) que Mercado Pago utiliza para redireccionar al usuario según el estado del pago.

Mercado Pago devuelve una URL (`checkoutUrl`) para redirigir al usuario al Checkout Pro, donde podrá realizar el pago utilizando una cuenta de comprador de prueba.

### 2. Cálculo del monto total y recargos

`PaymentCalculationService` recibe un resumen de la reserva (`ReservationSummaryResponse`) y calcula el monto total a pagar considerando:

- La tarifa por hora (`HourlyRateSnapshot`).
- El tiempo real de uso, considerando si la devolución fue tardía (`ActualReturnTime`).
- El posible recargo por devolución tardía.

Devuelve dos valores:

- `TotalAmount`: monto total calculado.
- `LateFee`: recargo aplicado por devolución tardía, si corresponde.

### 3. Verificación y confirmación del pago

Cuando el usuario realiza el pago, Mercado Pago lo redirige a la URL de retorno configurada:

`GET /api/Payment/pago-exitoso`

Este endpoint redirige al frontend (`payment-success.html`), enviando el identificador del pago de Mercado Pago mediante el parámetro `payment_id`.

La pantalla intermedia `payment-success.html` permite resolver el problema de redirección de Mercado Pago, que abría una nueva pestaña en lugar de regresar a la pestaña original donde se inició el pago.

Al cargarse la pantalla, su controlador JavaScript (`PaymentSuccessController`) obtiene el `payment_id` y ejecuta automáticamente:

`POST /api/Payment/verify/{mercadoPagoPaymentId}`

Este endpoint:

- Consulta a Mercado Pago el estado actual del pago.
- Deserializa el campo `ExternalReference` para obtener el `PaymentId` local y el `LateFee`.
- Obtiene la información del pago almacenado en la base de datos local.
- Actualiza su estado según el resultado de Mercado Pago (`approved`, `rejected` o `cancelled`).

En caso de aprobación:

- Actualiza el estado del pago a "Aprobado".
- Notifica al microservicio de reservas que el pago fue confirmado, enviando los detalles correspondientes mediante `PaymentConfirmationRequest`.
- El microservicio de reservas actualiza internamente el estado de la reserva.

Una vez recibida la respuesta del backend, la pantalla muestra los detalles del pago y notifica a la pestaña original mediante `postMessage` y `localStorage`, cuando corresponde.

Finalmente, comienza una cuenta regresiva de 15 segundos para cerrar la pestaña intermedia o regresar a la sección de actividad de la aplicación.

### 4. Comunicación entre microservicios

El microservicio de pagos utiliza `ReservationServiceClient` para comunicarse con el microservicio de reservas.

Para confirmar un pago, realiza una llamada HTTP POST a:

`POST /api/reservations/{reservationId}/payment`

Enviando un objeto de tipo `PaymentConfirmationRequest` con:

- `TotalAmount`
- `LateFee`
- `PaymentGateway` (en este caso, "MercadoPago")
- `TransactionId` (ID de transacción de Mercado Pago)

### 5. Flujo resumido

- Se consume una reserva desde el MS de pagos.
- Se calcula el monto y los posibles recargos.
- Se crea una preferencia de pago en Mercado Pago.
- El usuario completa el pago.
- Mercado Pago redirige al usuario a `/api/Payment/pago-exitoso`.
- PaymentMS redirige a la pantalla intermedia `payment-success.html`.
- JavaScript obtiene el identificador de la transacción y ejecuta automáticamente `/api/Payment/verify/{mercadoPagoPaymentId}`.
- Se actualiza el estado local y, si el pago fue aprobado, se notifica al MS de reservas.
- Se muestran los detalles del pago y se comunica el resultado a la pestaña original.
- Finaliza el proceso con la redirección o cierre de la pestaña intermedia.

---

# CONFIGURACIÓN

## Paso 1: Configuración del entorno

### 1.1 Configurar Access Token de Mercado Pago

**Obtener las credenciales de Mercado Pago:**

1. Ingresar a [Mercado Pago Developers](https://www.mercadopago.com.ar/developers).
2. Iniciar sesión y acceder a la sección "Tus integraciones".
3. Crear una aplicación siguiendo los pasos indicados.
4. Crear dos cuentas de prueba:
   - Una cuenta de COMPRADOR para realizar los pagos.
   - Una cuenta de VENDEDOR para recibirlos.
5. Ingresar a la cuenta de vendedor y crear una aplicación desde esa cuenta.
6. Obtener el Access Token correspondiente a las credenciales de prueba.

La cuenta de COMPRADOR se utilizará posteriormente para simular los pagos.

**Configurar el Access Token:**

Se recomienda utilizar User Secrets para evitar guardar credenciales sensibles en `appsettings.json`.

Desde la carpeta donde se encuentra `PaymentMS.csproj`, ejecutar:

```powershell
dotnet user-secrets set "MercadoPago:AccessToken" "TU_ACCESS_TOKEN"
```

### 1.2 Configurar URLs de Callback y Notificaciones

Utilizar [ngrok](https://ngrok.com/) para exponer el puerto HTTPS de PaymentMS y obtener una URL pública.

Con PaymentMS ejecutándose en `https://localhost:7059`, ejecutar:

```powershell
ngrok http https://localhost:7059
```

Copiar la URL HTTPS generada y configurarla mediante User Secrets:

```powershell
dotnet user-secrets set "MercadoPago:BackUrlBase" "https://TU_URL.ngrok-free.app"
```

Estas URLs de retorno son utilizadas por Mercado Pago para redireccionar al usuario según el resultado del pago:

- **Success:** pago exitoso.
- **Failure:** pago fallido.
- **Pending:** pago pendiente.

**Importante:** las BackUrls permiten redireccionar al usuario, pero no representan una notificación Webhook. Si ngrok genera una URL nueva, actualizar `BackUrlBase` y reiniciar PaymentMS.

### 1.3 Revisar y configurar los BaseUrl de HttpClient

Entrar en `appsettings.json` y verificar que las direcciones coincidan con los puertos de los servicios.

```json
{
  "MercadoPago": {
    "BaseUrl": "http://127.0.0.1:5500"
  },
  "ReservationService": {
    "BaseUrl": "https://localhost:7055"
  }
}
```

### 1.4 Ejecutar los microservicios

Verificar las siguientes direcciones locales (además de AuthMS y VehicleMS):

| Servicio | Dirección |
|---|---|
| Frontend | `http://127.0.0.1:5500` |
| PaymentMS | `https://localhost:7059` |
| ReservationMS | `https://localhost:7055` |

En Visual Studio:

1. Establecer PaymentMS como proyecto de inicio.
2. Presionar F5 o hacer clic en "Iniciar depuración".
3. Mantener el servicio ejecutándose durante las pruebas.

---

# PRUEBA COMPLETA DEL FLUJO

### 1. Obtener una reserva

Consumir una reserva del MS de reservas pasando el ID correspondiente:

`GET /api/Payment/reservation/{id}`

Se obtiene un response del siguiente estilo:

```json
{
  "reservationId": "a1e2b3c4-d5f6-7890-ab12-34567890cd01",
  "userId": 101,
  "vehicleId": "b2c3d4e5-f6a7-8901-bc23-45678901de01",
  "startTime": "2025-05-31T14:00:00Z",
  "endTime": "2025-05-31T16:00:00Z",
  "actualPickupTime": "2025-05-31T14:05:00Z",
  "actualReturnTime": "2025-05-31T15:55:00Z",
  "hourlyRateSnapshot": 501
}
```

### 2. Crear un pago a partir de la reserva

Utilizar el response obtenido en el paso anterior como `requestBody`:

`POST /api/Payment/from-reservation`

Se obtiene una URL de Checkout Pro de Mercado Pago y el `PaymentId` del pago persistido en la base de datos:

```json
{
  "checkoutUrl": "URL_DEVUELTA_POR_MERCADO_PAGO",
  "paymentId": "9943b049-6180-4b19-bc43-2aa96c514364"
}
```

### 3. Realizar el pago

Ingresar a la CUENTA COMPRADOR DE PRUEBA de Mercado Pago.

Copiar el `checkoutUrl` obtenido en el paso anterior, pegarlo en el navegador y realizar el pago simulado.

### 4. Retorno de Mercado Pago

Una vez realizado el pago, Mercado Pago redirige al usuario al endpoint:

`GET /api/Payment/pago-exitoso`

Este endpoint redirecciona al frontend:

`payment-success.html?payment_id={mercadoPagoPaymentId}`

La pantalla intermedia obtiene el identificador de la transacción y comienza automáticamente la verificación del pago.

### 5. Verificación automática del pago

El JavaScript de `payment-success.html` ejecuta:

`POST /api/Payment/verify/{mercadoPagoPaymentId}`

El parámetro `mercadoPagoPaymentId` corresponde al ID del pago asignado por Mercado Pago, no al GUID local obtenido al crear la preferencia.

El backend consulta el estado del pago en Mercado Pago, actualiza el registro local y, si fue aprobado, notifica al MS de reservas.

### 6. Visualización y retorno a la aplicación

Una vez recibida la respuesta del backend, `payment-success.html` muestra información relevante del pago, como:

- ID de transacción de Mercado Pago.
- Estado del pago.
- Monto.
- Mensaje devuelto por el backend, si corresponde.

También notifica a la pestaña original mediante `postMessage` y utiliza `localStorage` como mecanismo complementario.

Finalmente, después de 15 segundos, intenta cerrar la pestaña intermedia o regresar a la sección de actividad de la aplicación.

### 7. Confirmación en el MS de reservas

Cuando se verifica correctamente un pago aprobado, PaymentMS envía un `PaymentConfirmationRequest` al MS de reservas con la información relevante del pago.

ReservationMS recibe la notificación y actualiza el estado de la reserva.

Así finaliza el flujo de confirmación entre ambos microservicios.

### 8. Consultar un pago

Adicionalmente, se dispone de un endpoint para obtener la información de un pago persistido en la base de datos:

`GET /api/Payment/{id}`

El identificador corresponde al ID de la reserva asociada al pago.
