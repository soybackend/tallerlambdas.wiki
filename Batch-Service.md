En esta sección usted debe implementar una función que se ejecute cada vez que se inserta un registro sobre la tabla **Tickets** de la base de datos. Esta función debe tomar el valor insertado de la tabla tickets, calcular el valor total de la compra e ingresarlo en la tabla **Accounting**.

# Hands On

En esta parte del taller usted debe:

* Crear una función (BatchFunction) con los permisos suficientes para conectarse a **DynamoDB** y a **CloudWatch**, y adicionalmente con permisos para recibir streams de eventos desde **DynamoDB**.
  - Esta función debe procesar un evento de stream de DynamoDB cada vez que se inserta un registro en la tabla **Tickets**.
  - Se debe agregar un registro en la tabla **Accounting** con la información del total de la compra (cantidad de boletas * costo por unidad). El registro debe tener la siguiente información:

     | ID | Type | Value | CreatedDate |
     | :--- | :--- | :--- | :--- |
     | 232334499 | Income | 5000 | 23445445657567 |

**Nota:** El valor de la fecha de creación puede manejarse en milisegundos como se presenta en el ejemplo.

## Probando la función

* Pruebe su función con el siguiente documento. Este documento json simula un evento de prueba de inserción en la base de datos. Modifique la palabra ID_REGISTRO por el id de un registro de la tabla tickets en la base de datos. 

```json
{
  "Records": [
    {
      "eventID": "1",
      "eventVersion": "1.0",
      "dynamodb": {
        "Keys": {
          "ID": {
            "N": ID_REGISTRO
          }
        },
        "NewImage": {
          "Message": {
            "S": "New item!"
          },
          "ID": {
            "N": ID_REGISTRO
          }
        },
        "StreamViewType": "NEW_AND_OLD_IMAGES",
        "SequenceNumber": "111",
        "SizeBytes": 26
      },
      "awsRegion": "us-west-2",
      "eventName": "INSERT",
      "eventSourceARN": "arn:aws:dynamodb:us-west-2:account-id:table/ExampleTableWithStream/stream/2015-06-27T00:48:05.899",
      "eventSource": "aws:dynamodb"
    }
  ]
}
```
* El resultado de la configuración de la prueba debe ser similar al siguiente. 

![Paso2.19](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice39.JPG)

* Como puede observar en el evento no se presenta el contenido total de registro insertado sino únicamente su ID. Por lo tanto, usted debe consultar de la tabla tickets toda la información, procesarla y registrarla en la tabla de Accounting.

* Ejecute la prueba y verifique que el resultado no presente errores.

![Paso2.41](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice41.JPG)

* Ingrese a la consola de administración de DynamoDB y verifique que fue agregado el ingreso de los tickets como un nuevo registro. El resultado debe ser similar al siguiente:

![Paso2.41](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice42.JPG)

* Realice las siguientes pruebas a través de postman:
  - Haga una solicitud GET al recurso de la función Accounting. El resultado debería tener el código 200 y debe contener el listado de ingresos de la compañía.
  - Haga una solicitud POST al recurso de la función Tickets. El resultado debería tener código 200 almacenando una nueva compra de tickets en la aplicación.
  - Haga una solicitud GET al recurso de la función Tickets. El resultado debería ser el listado de compras de tickets en la aplicación (se presentará la última compra).
  - Repita la solicitud GET al recurso de la función Accounting. Se presentará que los ingresos han sido modificados dada la última compra de tickets.

![Paso2.41](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice43.JPG)

## Recursos

1. Para configurar un trigger de DynamoDB para la función, puede seguir estos pasos. Tenga presente que si las políticas del rol que tiene la función no están correctamente configuradas puede presentarse errores en el llamado.

  * Agregue un trigger de DynamoDB a la función. Observará que se requiere configuración para el trigger.

  ![Paso2.35](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice35.JPG)

  * Configure el trigger para que se active cada vez que suceda un cambio sobre la tabla **Tickets** en la base de datos.

  ![Paso2.36](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice36.JPG)

  * Guarde su configuración y habilite el trigger

  ![Paso2.37](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice37.JPG)

  * En la consola de administración de **DynamoDB** podrá observar que el trigger de la base de datos fue creado y está asociado a una función lambda.

  ![Paso2.40](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice40.JPG)

2. Para la configuración de políticas para el rol puede hacer uso de la documentación de [Policy Templates](https://docs.aws.amazon.com/lambda/latest/dg/policy-templates.html). Revise el template **Lambda DynamoDB stream**.

3. Para la conexión puede hacer uso de la librería **dynamodb-doc** (si programa en NodeJs), la cual es una librería suministrada por AWS para la conexión a su servicio. [Dydamo-Doc](https://github.com/awslabs/dynamodb-document-js-sdk)

4. Puede usar el siguiente tutorial donde se presenta un ejemplo de función que reacciona a eventos de DynamoDB [Dynamo-Stream](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial.html)

## Recomendación

Ya finalizado el taller recuerde ingresar a los servicios utilizados y eliminar todos los elementos creados para este taller. Esto nos evitará cobros posteriormente.

## Para calmar la curiosidad

Ahora que ya comprende como se configuran las funciones en AWS, ingrese nuevamente a la consola de Lambda, seleccione crear función > Blueprints y verifique los templates que tiene a su disposición. Seleccione el template **microservice-http-endpoint**, encontrará que este tipo de template ya viene configurado con todo lo necesario para el funcionamiento de un microservicio http, lo cual le ahorrará pasos que aquí realizamos manualmente. También puede verificar el template **dynamodb-process-stream**, el cual ya tiene todas las políticas configuradas para la implementación de funciones que reaccionan a eventos de dynamodb.

Diviertase!!
