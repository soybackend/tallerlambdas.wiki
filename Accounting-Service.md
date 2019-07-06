# Hands On

En esta parte del taller usted debe:

* Crear otra tabla en la base de datos con el nombre **Accounting** con id númerico con el nombre ID
* Crear una función (AccountingFunction) con los permisos suficientes para conectarse a **DynamoDB** y a **CloudWatch**. Utilice el mismo rol de la función TicketFunction
* La función debe tener un método: 
    1. **GET**: Retorna el listado de los movimientos de la compañía. Para este ejemplo, sólo se presentarán registros de ingresos.
* Agregar un trigger de API Gateway que permita solicitudes GET.

## Probando la función

* Pruebe su función en la consola de administración con el siguiente documento:
```json
{
  "httpMethod": "GET",
}
```

* Ejecute la prueba y verifique que está respondiendo correctamente. Para esta primera prueba la lista de items debería encontrarse vacía.

![Paso2.26](https://github.com/soybackend/tallerlambdas/blob/master/Step2/microservice26.JPG)

* Pruebe ejecutando una solicitud GET desde postman al recurso definido para esta función.

Al finalizar esta implementación usted tiene una función que permite agregar y consultar compras, y otra que muestra los ingresos de la compañía, ahora usted debe crear una función que tendrá un trigger de DynamoDB para registrar ingresos a partir de compras.

[Siguiente paso - Batch service](https://github.com/soybackend/tallerlambdas/wiki/Batch-Service)