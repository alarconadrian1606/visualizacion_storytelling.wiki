## Dashboard: Salarios del mundo
### Dataprep

En primer lugar, se utilizó como base el siguiente [dataset](https://docs.google.com/spreadsheets/d/1IPS5dBSGtwYVbjsfbaMCYIWnOuRmJcbequohNxCyGVw/edit?resourcekey#gid=1625408792). A continuación, se podrá encontrar más detalle:

#### Origen

Base de datos "Ask a Manager Salary Survey 2021" de AskAManager.org, que contiene información de respuestas acerca de los salarios de diversos gerentes y jefes alrededor del mundo

#### Variables iniciales

* How old are you? (texto) : Indica el rango de edad del encuestado
* Industry (texto): Indica la industria donde trabaja el encuestado
* Job title (texto): Indica el cargo que tiene el encuestado
* Additional context on job title (texto): Indica información complementaria del cargo del encuestado
* Annual salary (float): Indica el salario anual
* Other monetary comp (float): Indica otros beneficios monetarios adicionales al salario anual
* Currency (texto): Moneda en la que está expresada el salario anual
* Currency - other (texto): Moneda en la que está expresada los beneficios monetarios adicionales
* Additional context on income (texto): Información adicional de los beneficios y salario anual indicados
* Country (texto): País de residencia
* State (texto): Estado de residencia
* City (texto): Ciudad de residencia
* Overall years of professional experience (texto): Experiencia profesional en años
* Years of experience in field (texto): Años de experiencia en la rama actual, en años
* Highest level of education completed (texto): Mayor nivel de educación alcanzado
* Gender (texto): Sexo del encuestado
* Race (texto): Raza autopercibida del encuestado

Este dataset pasó por un proceso de modelamiento y limpieza de datos donde se generaron 3 nuevas variables que se detallan a continuación:

#### Variables agregadas

* Country (texto): Homologación del campo Country
* Real currency (texto): Homologación de los campos Currency y Currency - other
* salario_anual_cop (float): Conversión del campo Annual Salary a COP (pesos colombianos)
* compensaciones_cop (float): Conversión del campo Other monetary comp a COP (pesos colombianos)
* total_comp: Suma de los campos salario_anual_cop y compensaciones_cop

#### Procedimiento de limpieza de datos

Para limpiar el dataset original, se hizo uso de una combinación de métodos automatizados y métodos manuales. En primer lugar, el campo Country se homologó manualmente en el total de los casos. Lo que se hizo fue revisar el dataset, haciendo uso de Excel, y se comenzó a homologar los valores ahí existentes. En caso de existir valores que correspondían a comentarios, se procedió a verificar la ciudad para poder asignar así un país. En caso de no poder reconocer la ciudad, se procedió a eliminar dichos registros. La homologación manual incluyó considerar siempre la primera letra mayúscula y las demás minúsculas. Asimismo, este procedimiento implicó colocar todos los campos referentes a Estados Unidos como USA y todos los campos referentes a Inglaterra como UK.

Una vez homologado el campo country, se procedió a realizar la limpieza y cálculo de las otras variables. En este caso, se utilizó un script de Python 