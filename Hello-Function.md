Antes de iniciar, acceda a AWS. En caso de no tener una cuenta debe crearla en el siguiente [Link](https://aws.amazon.com/es/)

AWS Lambda ofrece una serie de templates para construir funciones las cuales permiten que un desarrollador pueda desplegar aplicaciones rápidamente y sin tener que preocuparse tanto por la configuración. Sin embargo, para este taller no utilizaremos templates sino que crearemos cada componente manualmente para entender todo el proceso de configuración.

El primer paso antes de crear nuestra función será configurar un rol con las políticas y permisos necesarios. 

## Agregando un role

* Al acceder a su cuenta encontrará que en la parte superior izquierda podrá desplegar todos los servicios a los que tiene acceso en AWS. Acceda al servicio IAM en la lista de servicios el cual encontrará en la sección Security, Identity & Compliance

![Paso1.1](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello29.JPG)

* Lo primero que haremos será crear un conjunto de políticas para el rol que tendrá nuestra función. Diríjase a la sección **Policies** y seleccione **Create Policy**.

![policies](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello23.JPG)

* En el editor diríjase a la consola de JSON y pegue el siguiente documento.

![json policy](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello24.JPG)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": [
        "arn:aws:logs:*:*:*"
      ]
    }
  ]
}   
```
* Este documento está basado en el template policy **Basic Edge Lambda Permissions**, el cual configura los permisos para interactuar con el servicio cloudwatch. Si desea conocer más de los Policy Templates, puede encontrar más información en el siguiente link: [Policy Templates](https://docs.aws.amazon.com/lambda/latest/dg/policy-templates.html#EdgeExecutionRole)

* En la siguiente sección verifique que el conjunto de políticas está correctamente configurado, digite un nombre y seleccione **create policy** 

![create policy](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello25.JPG)

* Al finalizar la creación de políticas acceda a la sección **Roles** y seleccione **create role**.

* En el primer paso seleccione **Lambda** y después siguiente

![lambda role](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello26.JPG)

* En este paso se configura los permisos para el rol, seleccione el conjunto de políticas creado anteriormente 

![lambda role](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello27.JPG)

* Por último, verifique la configuración del rol, digite el nombre y seleccione crear rol.

![lambda role](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello28.JPG)

Con nuestro rol creado, ahora crearemos nuestra función.

## Hello world Function

* En la lista de servicios, seleccione el servicio Lambda el cual lo podrá encontrar en la sección servicios de cómputo.

![Paso1.1](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello1.JPG)

* Seleccione crear una función.

* En la siguiente sección encontrará que AWS ofrece cierta cantidad de templates (principalmente en Python y Nodejs) para la creación de sus funciones. Estos templates ya vienen preconfigurados con las políticas necesarias para comunicarse con otros servicios e incluso con código implementado que se puede utilizar como base de nuestra función. Sin embargo, como se dijo antes, para este taller todo será desarrollado manualmente. Con el conocimiento adquirido usted podrá hacer uso de los templates en su proyecto dado que ya comprende como están configurados.

* Seleccione **Author From Scratch**

![Paso1.3](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello3.JPG)

* Configure su servicio de la forma que se presenta en la siguiente imagen. El rol seleccionado será el que usted configuró en pasos anteriores.

![Paso1.4](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello4.JPG)

* Al crear la función se presentará una página donde podrá configurar y gestionar su función. En la pestaña de configuración se presenta el diseño de la función donde puede encontrar su función y con cuales servicios está asociada. Para este ejemplo la función tiene una conexión con el servicio CloudWatch.

![Paso1.5](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello5.JPG)

* En el segmento de diseño seleccione su función y revise las secciones de configuración que encontrará, entre ellas: código de la función, variables de ambiente, configuración básica, y concurrencia. 

* Una función en Lambda se compone entre otras cosas de un handler; un segmento de código que será ejecutado como respuesta a un evento. En el caso de Nodejs el handler es una función que recibe tres parámetros: event (objeto con los datos de entrada), context (información de la ejecución) y callback (usado para retornar valores si se requiere). 
En cada lenguaje el handler se define de forma diferente, para mayor información del modelo de programación de las funciones puede ingresar al siguiente link: [Programming model](https://docs.aws.amazon.com/lambda/latest/dg/programming-model-v2.html)

* En la sección de Código de la función (Function Code) pegue el siguiente código en Nodejs:
```javascript
exports.handler = (event, context, callback) => {
    console.log("Probando mi primera función lambda");
    callback(null, 'Hello World!');
};
```
* Y en Python
```python
def lambda_handler(event, context):
    print ('Probando mi primera función lambda')
    return 'Hello world'
```

* Guarde los cambios. El resultado deber ser similar al que se presenta a continuación:

![Paso1.6](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello6.JPG)

* Ahora vamos a probar la función, para ello presione el botón test ubicado en la parte superior derecha de la ventana. Dado que no hay una prueba previamente configurada se presentará una página para configurar los detalles de la prueba. Configure la prueba como se muestra a continuación:

![Paso1.7](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello7.JPG)

* Guarde la prueba y ejecútela con el botón Test. Se debe presentar un resultado como el siguiente:

![Paso1.9](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello9.JPG)

* Como puede observar, en la consola de nuestra función se presenta el resultado de la prueba al igual que un log output. Sin embargo, en ejecución no tendremos esta consola por lo que será necesario aprender como acceder a los logs generados por nuestra función.

## Revisando logs en CloudWatch

* Acceda a la consola de administración del servicio CloudWatch por medio de la lista de servicios

![cloudwatch service](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello32.JPG)

* En la consola de administración diríjase a la sección Logs y seleccione el grupo de log con el nombre de la función

![log group](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello30.JPG)

* Seleccione el log con la fecha más reciente y verifique que la línea "Probando mi primera función lambda" se encuentra.

![log function](https://github.com/soybackend/tallerlambdas/blob/master/Step1/Hello31.JPG)

* De esta manera usted puede verificar que errores se presentan en la ejecución de sus funciones sobre AWS Lambda

Ya hemos creado y probado una primera función en AWS Lambda, el siguiente paso es conectar nuestra función con el API Gateway de AWS. 

[Siguiente paso - Conectar con el API Gateway](https://github.com/soybackend/tallerlambdas/wiki/API-Gateway)