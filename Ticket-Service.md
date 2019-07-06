En esta sección usted debe implementar la función Ticket (TicketFunction).

## Preparando la base de datos

* Seleccione en la lista de servicios el servicio **DynamoDB** el cual encontrará en la sección Database

![Paso2.10](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice10.JPG)

* Dentro del servicio seleccione la opción **Create Table**. Crearemos la tabla Tickets la cual tendrá un identificador con nombre ID de tipo numérico.

![Paso2.12](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice12.JPG)

* Seleccionamos nuevamente la opción **Create Table**. Ahora crearemos la tabla Accounting la cual tendrá un identificador con nombre ID de tipo String.

![Paso2.14](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice14.JPG)

* El resultado debería verse como se presenta a continuación

![Paso2.15](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice15.JPG)

# Hands On

A partir de este momento usted deberá implementar por su cuenta cada servicio valiéndose del conocimiento adquirido previamente, la documentación oficial de AWS y en menor medida, la ayuda del monitor y los profesores del curso. En esta parte del taller usted debe:

* Crear una función (TicketFunction) con los permisos suficientes para conectarse a **DynamoDB** y a **CloudWatch**.
* La función debe tener dos métodos: 
  - **GET**: Retorna el listado de todas las compras de tickets 
  - **POST**: Crea una nuevo registro en la tabla Tickets de DynamoDB con la información de una compra. El cuerpo de la solicitud POST es de la siguiente forma, la cual representa una compra de 3 tickets a un costo de 1000 por unidad en la película batman.
```
{ 
  "movie": "Batman",
  "quantity": 3,
  "cost": 1000
}
```
* Agregar un trigger de API Gateway que permita solicitudes GET y POST.

## Probando la función

* Pruebe su función en la consola de administración con los siguientes documentos:
```json
{
  "httpMethod": "POST",
  "body": "{\"movie\": \"Batman\",\"quantity\": 3,\"cost\": 1000}"
}
```
```json
{
  "httpMethod": "GET",
}
```
* Al ejecutar la prueba se debe presentar un resultado con código de estado 200 que indica que los datos fueron almacenados en la base de datos.

![Paso2.16](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice16.JPG)

* Diríjase a la consola de administración de **DynamoDB** y verifique que los datos fueron agregados a la tabla Tickets. Guarde el ID del registro dado que se necesitará posteriormente.

![Paso2.17](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice17.JPG)

* Haciendo uso de Postman realice una solicitud **POST** al path del recurso configurado en el API Gateway

![Paso2.18](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice18.JPG)

* Haciendo uso de Postman realice una solicitud **GET** al path del recurso configurado en el API Gateway, se deben presentar todas las compras de tickets

![Paso2.19](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice19.JPG)

## Recursos

* Para la configuración de políticas para el rol puede hacer uso de la documentación de [Policy Templates](https://docs.aws.amazon.com/lambda/latest/dg/policy-templates.html). Revise el template **Simple-Microservice**.

* Para la conexión con DynamoDB en el caso de NodeJS puede hacer uso de la librería **dynamodb-doc**, la cual es una librería suministrada por AWS para la conexión a su servicio. Esta librería se carga en el momento de la ejecución de la función por lo que no debe ser descargada ni instalada. Si desea conocer más de la librería [Dydamo-Doc](https://github.com/awslabs/dynamodb-document-js-sdk) o las librerías de aws-lambda en Nodejs, puede visitar el siguiente link: [aws-labs](https://github.com/awslabs).

* En el caso de utilizar Python, puede hacer uso de la librería boto3 para manejar la conexión con la base de datos en dynamo. [Ver Boto3](https://boto3.readthedocs.io/en/latest/)

* Recuerde que puede verificar los logs en el servicio CloudWatch

Al finalizar la implementación de la función de Tickets, el siguiente paso es configurar la función de Accounting.

[Siguiente paso - Accounting function](https://github.com/soybackend/tallerlambdas/wiki/Accounting-Service)