# Taller – Integración de aplicaciones en Café Nube

**Materia:** Gestión de Servicios Cloud  
**Estudiante:** Diego Loza  
**Usuario de GitHub:** didanloza-eng  
**Número de lista:** 03  
**Puerto utilizado:** 8003

## Parte 1 — Transferencia de archivos

### a) ¿Cuánto vendió Café Nube en total y cuánto por producto?

| Producto | Ventas |
|---|---:|
| Café americano | $4.50 |
| Jugo natural | $5.40 |
| Sanduche mixto | $8.25 |
| **Total** | **$18.15** |

### b) ¿Qué sucede si se agrega una columna descuento?

El resultado del cálculo sería incorrecto porque el comando awk utiliza posiciones específicas de las columnas. Al agregar una nueva columna, las posiciones de cantidad y precio cambian. Para evitar este problema, caja y contabilidad deben acordar una estructura fija del archivo CSV y comunicar cualquier modificación de su formato.

### Evidencia

![Transferencia de archivos](evidencias/01-ventas.png)

---

## Parte 2 — Base de datos compartida: caja y bodega

### a) ¿Cuánto pan ve la bodega después de la venta y cuánto tardó en enterarse?

La bodega visualiza 35 unidades de pan, debido a que inicialmente tenía 40 y la caja registró una venta de cinco sanduches. La actualización estuvo disponible inmediatamente después de confirmar la transacción, sin necesidad de transferir archivos.

### b) Una ventaja y un riesgo concreto de este estilo para Café Nube.

- **Ventaja:** La caja y la bodega pueden consultar información actualizada del inventario utilizando una misma base de datos.
- **Riesgo:** Existe un alto acoplamiento entre las aplicaciones. Si la caja cambia el nombre de la columna cantidad, las consultas de la bodega podrían dejar de funcionar.

### Evidencia

![Base de datos compartida](evidencias/02-sqlite.png)

---

## Parte 3 — Invocación remota: la API del menú

### a) ¿Qué código HTTP devolvió cada consulta y qué significa cada uno?

| Consulta | Código | Significado |
|---|---|---|
| menu.json | 200 | La solicitud fue exitosa y se obtuvo el menú. |
| precios.json | 404 | El archivo solicitado no existe en el servidor. |
| menu.json con el servidor apagado | 7 | Código de salida de curl que indica que no se pudo establecer la conexión. |

### b) ¿Qué le pasa a la app móvil cuando la API está apagada y qué servicio de AWS usarías para publicar esta API?

Cuando la API está apagada, la aplicación móvil no puede consultar el menú ni obtener los precios actualizados. Esto ocurre porque la comunicación es síncrona y depende de la disponibilidad del servidor.

Utilizaría Amazon API Gateway para publicar y administrar la API, junto con AWS Lambda para procesar las solicitudes.

### Evidencia

![API del menú](evidencias/03-api.png)

---

## Parte 4 — Mensajería: pedidos para cocina y caja

### a) ¿Por qué la app móvil no tuvo que esperar a que la cocina estuviera atendiendo?

Porque la comunicación mediante colas es asíncrona. La aplicación móvil puede enviar los pedidos sin esperar una respuesta inmediata de la cocina. Los mensajes permanecen almacenados hasta que puedan ser procesados.

### b) ¿Qué pasa con los pedidos de la caja si la cocina se cae?

Los pedidos de la caja no se ven afectados, debido a que cada aplicación dispone de su propia cola. La caja puede continuar trabajando mientras los pedidos de cocina permanecen pendientes hasta que esta vuelva a funcionar.

### c) ¿Qué servicios de AWS harían el papel de entrada y de las dos colas?

Utilizaría Amazon SNS para recibir y distribuir los mensajes a las aplicaciones suscritas y Amazon SQS para almacenar los pedidos en dos colas independientes, una para cocina y otra para caja.

### Evidencia

![Mensajería y colas](evidencias/04-colas.png)

---

## Parte 5 — Recomendación al dueño

| Necesidad de Café Nube | Estilo recomendado | Justificación | Servicio de AWS |
|---|---|---|---|
| Antes de cobrar, la caja debe confirmar al instante si queda pan. | Invocación remota (API) | Permite obtener información actualizada en tiempo real mediante una comunicación síncrona, sin acceder directamente a la base de datos de la bodega. | Amazon API Gateway y AWS Lambda |
| Al cierre del día, contabilidad recibe todas las ventas. | Transferencia de archivos | No requiere información en tiempo real y permite utilizar un formato CSV acordado entre las aplicaciones, reduciendo el acoplamiento. | Amazon S3 |
| Un pedido de la app móvil debe avisar a cocina, caja y al programa de puntos, aunque alguno esté caído. | Mensajería | La comunicación asíncrona y el bajo acoplamiento permiten que cada aplicación procese sus mensajes de manera independiente. | Amazon SNS y Amazon SQS |

## Autoevaluación

- [x] Respondí todas las preguntas de las partes 1 a 4.
- [ ] Mis capturas muestran mi usuario y mi puerto, y no muestran contraseñas.
- [ ] Hice al menos 5 commits etiquetados con el nombre de la carpeta.
- [ ] La revisión automática de Actions aparece en verde.

## Referencias

- OpenAI. (2026). ChatGPT. Herramienta de apoyo para la comprensión de conceptos, comandos y redacción del taller. https://chatgpt.com/
- Material de la asignatura Gestión de Servicios Cloud, Unidad 3, Tema 2.1: Tipos de integración.