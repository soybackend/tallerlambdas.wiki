Bienvenido al primer taller del curso de Arquitectura de software, en este taller usted trabajará en la implementación de una aplicación de compra de tickets usando serverless. 

# Contexto

AWS Lambda es un servicio de cómputo que le permite correr código sin necesidad de aprovisionar y/o gestionar servidores. El desarrollador solo debe subir su código y el servicio se encarga de ejecutarlo de forma automática como respuesta a ciertos eventos. Lambda gestiona los recursos automáticamente por lo que puede escalar una aplicación permitiendo responder desde pocas solicitudes a miles por segundo [[Fuente]](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html). 

Lambda soporta actualmente Nodejs, Java, C#, Go y Python. En este taller usted podrá trabajar en el lenguaje que prefiera, sin embargo, los ejemplos brindados serán en Nodejs.

Lambda será el servicio que utilizaremos en este taller para la implementación de nuestra arquitectura Serverless pero no es el único proveedor que puede utilizar en el desarrollo de su proyecto. Si está interesado en conocer de otras alternativas le recomendamos revisar los siguientes links:

* [Azure Functions](https://azure.microsoft.com/en-us/services/functions/)
* [Google Functions [Beta]](https://cloud.google.com/functions/docs/)
* [IBM OpenWhisk](https://www.ibm.com/cloud/functions)

Más alternativas
* [Spotinst](https://spotinst.com/)
* [Kubeless](http://kubeless.io/)
* [Oracle Fn](http://fnproject.io/)

**Importante**: La capa gratuita de Lambda comprende un millón de solicitudes y 400 GB/segundo de tiempo de cómputo gratuitos al mes [[Fuente]](https://aws.amazon.com/es/lambda/pricing/). El desarrollo de este taller no hará de ninguna manera que se excedan esos límites, sin embargo, recomendamos que al finalizar este taller elimine todos los elementos y archivos creados en los servicios usados.

# Objetivos

Este taller está enfocado en presentar tecnologías que le permitirán acercarse de primera mano a la implementación de una arquitectura orientada a microservicios. Se espera que al finalizar el estudiante:

* Entienda el concepto, funcionamiento e implementación de microservicios en una arquitectura serverless
* Comprenda la configuración de funciones en un proveedor serverless
* Pueda configurar correctamente políticas y roles para funciones sobre AWS
* Configure APIs para sus microservicios en AWS
* Comprenda el funcionamiento de los servicios IAM, CloudWatch, API Gateway, DynamoDB y AWS Lambda
* Pueda implementar funciones que reaccionan a eventos de otros servicios como son: API Gateway o DynamoDB

# Hands On

Este taller se divide en dos partes, en la primera parte usted seguirá un ejemplo paso a paso para desplegar una función básica que responde a eventos desde el API Gateway. Con base en el conocimiento adquirido usted debe implementar tres funciones que simulan el funcionamiento de una aplicación para gestionar compra de tiquetes de un cine. 

Un modelo de contexto de la implementación que debe realizar es la siguiente

![modelo](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice44.JPG)

### Paso 1: Hello World
En este segmento usted conocerá los conceptos básicos para el despliegue de una función en AWS Lambda
[Paso 1: Hello World](https://github.com/soybackend/tallerlambdas/wiki/Hello-From-Serverless)

### Paso 2: Ticket Application
Con el conocimiento adquirido en la primera parte del taller, usted debe implementar tres funciones para simular el funcionamiento de un sistema de compra de tickets.
[Paso 2: Ticket Application](https://github.com/soybackend/tallerlambdas/wiki/Hands-On)

# Entregables

El desarrollo de este taller es grupal. Usted debe:

## Para el Paso 1
1. Enviar un documento con capturas de pantallas del paso a paso del proceso realizado en el taller.

## Para el Paso 2
1. Enviar un documento con capturas de pantallas del paso a paso del proceso realizado en el taller.
2. Enviar el enlace al reposotorio de código implementado en este taller o el código en archivos zip. Los archivos de entrega son:
   * Archivo de código de la función TicketFunction.
   * Archivo de código de la función AccountingFunction
   * Archivo de código de la función BatchFunction
   * Archivo json para la configuración de políticas de la función TicketFunction y AccountingFunction
   * Archivo json para la configuración de políticas de la función BatchFunction


# Referencias

* [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
* [Lambda Dynamo Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial.html)
* [AWS DynamoDB](https://aws.amazon.com/es/dynamodb/)
* [Amazon API gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
* [AWS Policy Templates](https://docs.aws.amazon.com/lambda/latest/dg/policy-templates.html)