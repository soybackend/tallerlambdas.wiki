Con los conocimientos adquiridos en la primera parte del taller usted ya puede configurar sus primeras funciones sobre AWS Lambda. En esta parte del taller usted debe implementar una aplicación básica de registro de compra de tickets y gestión de ingresos. Estas tres funciones se deben conectar al servicio de **Dynamo DB** para modificar y consultar datos. El modelo de ejecución de nuestro taller es el siguiente

![modelo](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice44.JPG)

- La primera función (Ticket function) se encargará de consultar y almacenar datos de compra de tickets en un cine. Cada compra tiene el nombre de la película de la venta, la cantidad de tickets vendidos y el costo por unidad.
- la segunda función (Accounting function) se encargará de presentar los ingresos por compra de tickets.
- la tercera función (Batch function) se encargará de registrar los datos de ingresos cada vez que se realiza una compra de tickets.

## Conceptos 

Para esta segunda parte del taller necesitamos tener claros los siguientes conceptos:

### DynamoDB

DynamoDB es un servicio de base de datos NoSQL ofrecido por AWS, compatible con bases de datos llave-valor. Dynamo es administrado completamente en la nube, es escalable, flexible y de alto desempeño lo cual permite responder a múltiples consultas en tiempos muy cortos. Para conocer más de las características de Dynamo puede revisar su documentación oficial en [Dynamo DB page](https://aws.amazon.com/es/dynamodb/).

### Postman

Postman es una herramienta que facilita el desarrollo, documentación y pruebas de un API Web. Con esta aplicación usted puede validar el funcionamiento de sus servicios web de una forma rápida y sencilla. En caso de no tener instalado postman, puede descargarlo del siguiente link [Postman](https://www.getpostman.com/). 

## Entregables

El desarrollo de este taller es individual. Usted debe:

1. Crear un repositorio de entrega de su código utilizando el siguiente link [github classroom](https://classroom.github.com/a/byqFnr6c)
2. Subir a la raíz del repositorio (sin estructura de carpetas) el código implementado en este taller. Los archivos de entrega son:
   * Archivo de código de la función TicketFunction.
   * Archivo de código de la función AccountingFunction
   * Archivo de código de la función BatchFunction
   * Archivo json para la configuración de políticas de la función TicketFunction y AccountingFunction
   * Archivo json para la configuración de políticas de la función BatchFunction
3. No olvide modificar el archivo README

## Taller Paso 2

El paso 2 del taller está enfocado en implementar funciones que se conectan a otros servicios y responden a cambios en bases de datos, usted debe completar las siguientes tareas:

1. [Ticket Service](https://github.com/soybackend/tallerlambdas/wiki/Ticket-Service)
2. [Accounting Service](https://github.com/soybackend/tallerlambdas/wiki/Accounting-Service)
3. [Batch Service](https://github.com/soybackend/tallerlambdas/wiki/Batch-Service)