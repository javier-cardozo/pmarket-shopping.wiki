==Servicios para lista de compras==

{| class="wikitable sortable"
|-
! Método
! Descripción
! Path
! Response
|-
| POST
| Administración de listas de compras asociado a usuario o grupo
| /shoppings/save/
| Only HTTP RESPONSE
|-
| GET
| Búsqueda de lista de compras por usuario
| /shoppings/audience/search/{user}
| List<ShoppingMissingDTO>
|-
|}

==Administración de listas de compras asociado a usuario o grupo==
Servicio para el alta, baja y modificación

====Ejemplo====
* Body (requet):{
    "name": "shoppingTest",
    "audience":
	{
	"name": "javier",
	"type": "USER"	
	},
    "created": "2019-12-01T23:21:21",
    "eliminated": false,
    "version": "7",
    "id": "5de44af1a1117a4dd55e17c1"
}

====Request====
https://[host]/shoppings/save/

==Búsqueda de lista de compras por usuario==
Servicio que permite resolver un caso. Para dicho caso se permite modificar el estado, agregar una nota y configurar la razón de la resolución.

====Ejemplo====
* "user": Nombre del usuario

====Request====
http://[host]/shoppings/save/

====Response====
<source lang="javascript">
[
{
    "name": "shoppingTest",
    "audience":
	{
	"name": "javier",
	"type": "USER"	
	},
    "created": "2019-12-01T23:21:21",
    "eliminated": false,
    "version": "7",
    "id": "5de44af1a1117a4dd55e17c1"
}
]
</source>