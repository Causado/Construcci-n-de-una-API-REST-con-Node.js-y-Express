# Mi API REST de Usuarios
## Instalación
```
git clone <https://github.com/Causado/Construcci-n-de-una-API-REST-con-Node.js-y-Express.git>
cd mi-api
npm install
```
## Ejecución
```
node index.js
```
## Autenticación
Todas las peticiones requieren el header:
```
x-api-key: mi-clave-secreta-2024
```
## Endpoints
| Método | Ruta | Descripción |
|---------|-------------------|---------------------------|
| GET | /usuarios | Listar todos |
| GET | /usuarios/:id | Obtener uno por ID |
| POST | /usuarios | Crear usuario |
| PUT | /usuarios/:id | Actualizar usuario |
| DELETE | /usuarios/:id | Eliminar usuario |
| GET | /usuarios?rol=X | Filtrar por rol |

## Analisis sync vs async 
## Programación Síncrona (Sync)
Es cuando las instrucciones se ejecutan una tras otra, en orden.
Cada tarea espera a que la anterior termine.
## Ejemplo
console.log("Inicio");
console.log("Proceso");
console.log("Fin");
## Características:
| Flujo simple y fácil de entender
| Bloquea la ejecución
| Más lenta si hay tareas pesadas
## Desventajas:
| Si una tarea tarda, todo se detiene
| No es eficiente para servidores
-------------------------------------------
## Programación Asíncrona (Async)
Permite ejecutar tareas sin bloquear el flujo principal.
El programa sigue corriendo mientras espera resultados.
## Ejemplo
console.log("Inicio");

setTimeout(() => {
  console.log("Proceso");
}, 2000);

console.log("Fin");

## Características:
| No bloquea la ejecución
| Más eficiente
| Ideal para APIs y servidores
## Desventajas:
| Más compleja
| Puede generar errores si no se maneja bien
