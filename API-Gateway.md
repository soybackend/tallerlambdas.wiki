Al igual que en nuestro taller anterior haremos uso de un API Gateway para ofrecer una interfaz única con nuestras aplicaciones. Para este taller utilizaremos el servicio de API Gateway de AWS del cual puede encontrar la documentación en la página oficial del servicio [API Gateway](https://aws.amazon.com/es/api-gateway/).

## Configurando un API

* Acceda al servicio **API Gateway** por medio del listado de servicios.

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello15.JPG)

* Seleccione **Get Started** y después seleccione New API. Configure su API como se presenta en la siguiente imagen. Para nuestro ejemplo el nombre de nuestro API será serverless. 

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello33.JPG)

* Agregue un recurso al API, para ello seleccione **Create Resource** del menú de acciones.

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello34.JPG)

* Agregue el nombre que usted desee y cree el recurso

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello35.JPG)

* Por medio del botón de actions agregue al recurso el método GET y configure el llamado a la función que creó anteriormente.

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello36.JPG)

* El resultado final de la configuración del API debe ser como se presenta a continuación. Si desea realice una prueba por medio del botón test.

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello37.JPG)

* Por medio del botón de actions seleccione Deploy API.

![API](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello38.JPG)

* Al final se presentará el path de API por el cual podremos acceder por medio de nuestro navegador.

## API Gateway Trigger

El modelo de ejecución de nuestra implementación es el siguiente: Cuando un cliente realice una solicitud al recurso definido en el API Gateway, se creará un evento y se disparará la ejecución de nuestra función (recuerde el concepto de handler). 

![Paso1.10.1](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello22.JPG)

* Acceda nuevamente a la función **HelloFunction** y diríjase al segmento donde se presenta el diseño de la función. Encontrará que ahora existe una asociación de un trigger del API Gateway conectado a nuestra función. Al seleccionar el Trigger en el diseño encontrará un resumen con la descripción del Trigger, en este resumen se presenta el path por el que puede acceder de forma remota.

![Paso1.13](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello13.JPG)

## Probando la función 

* Ejecute la prueba configurada anteriormente y verifique el acceso al servicio por medio de su navegador. 

![Paso1.14](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello14.JPG)

* Como puede observar se presenta un error en la respuesta de la función. El problema radica en que dada la configuración de nuestro API este no procesa adecuadamente las respuestas HTTP de nuestra función; Nuestra función procesa el evento correctamente, sin embargo, al ejecutar la función callback el API Gateway no comprende la respuesta. Modificaremos el código de nuestra función para que pueda procesar una respuesta HTTP. Copie y pegue el código que se presenta a continuación en la sección de **Function Code**. Revise el código y comprenda su funcionamiento, este será la base para la siguiente parte del taller.

```javascript
console.log('Hello World function');

exports.handler = function(event, context, callback){
    switch (event.httpMethod) {
        case 'GET':
            callback(null, {
                  statusCode: 200,
                  headers: { "Content-Type": "application/json" },
                  body: JSON.stringify({"resp":"Hello, World!"})
            });
            break;       
        default:
            callback(null, {
                  statusCode: 400,
                  headers: { "Content-Type": "application/json" },
                  body: JSON.stringify({"resp":`Unsupported method "${event.httpMethod}"`})
            });
    }
   
};
```
* En python 2.7
```python
import json

def lambda_handler(event, context):
 operation = event['httpMethod']
 if operation == 'GET':
  return {
  'statusCode': '200',
  'body': json.dumps({"resp":"Hello, World!"}),
  'headers': {
     'Content-Type': 'application/json',
     },
   }
 else:
  return {
  'statusCode': '200',
  'body': json.dumps({"resp":"Unsupported method "+ operation }),
  'headers': {
    'Content-Type': 'application/json',
     },
  }
```
* Si realiza nuevamente la solicitud por medio de su navegador se debe presentar un mensaje como el que se presenta a continuación:

![Paso1.21](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello21.JPG)

* Modifique la prueba de la función por el siguiente documento y pruebe nuevamente.
```
{
  "httpMethod": "GET"
}
```
Si terminó esta sección correctamente, ya tiene los conocimientos básicos para implementar una aplicación con microservicios. Realice la [segunda parte del taller](https://github.com/soybackend/tallerlambdas/wiki/Hands-On) en el lenguaje que usted prefiera.