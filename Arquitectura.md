<img width="703" height="633" alt="image" src="https://github.com/user-attachments/assets/514728e7-d8fe-4ceb-a6c5-de4882edc6cb" />
# Decisiones de arquitectura — Vinilos Android
 
---

# Consideraciones de Arquitectura
 
## Por qué MVVM
 
Android destruye y recrea las pantallas constantemente — al rotar el teléfono, al recibir una llamada, al cambiar de app. Con patrones como MVP o MVC, eso significa perder el estado de la pantalla y empezar de cero. El ViewModel de Jetpack sobrevive a esos eventos porque no tiene ninguna referencia directa a la pantalla. Elegimos MVVM para eliminar esa categoría de bugs sin esfuerzo adicional.
 
---
 
## Por qué LiveData
 
LiveData sabe cuándo la pantalla está visible y cuándo no. Si el Fragment se destruye, deja de emitir datos automáticamente — evitando el crash más común en Android, que es intentar actualizar una vista que ya no existe. La alternativa (RxJava) es más poderosa pero tiene una curva de aprendizaje alta y más riesgo de fugas de memoria. Para un equipo de cuatro personas en ocho semanas, LiveData es más seguro y productivo.
 
---
 
## Por qué Repository
 
Sin Repository, cada ViewModel tendría que decidir solo si llama a la API o usa datos guardados — esa lógica se repetiría cinco veces. El Repository centraliza esa decisión: primero busca en el dispositivo (rápido), y si no tiene datos frescos, llama al servidor. Si el backend cambia mañana, solo se toca el Repository. El resto del código no se entera.
 
---
 
## Por qué Retrofit
 
Retrofit convierte la API en una interfaz Kotlin con anotaciones simples (`@GET`, `@POST`). La alternativa más cercana, OkHttp directo, obliga a escribir manualmente todo el código de conexión para cada endpoint. Volley, la opción de Google, no soporta coroutines y obliga a usar callbacks anidados que son difíciles de leer y mantener. Retrofit con `suspend fun` es limpio, directo y estándar en el ecosistema Android.
 
---
 
## Por qué Room
 
El backend de Vinilos corre en un plan gratuito (Heroku) y puede tardar hasta 30 segundos en responder tras un período inactivo. Sin caché, el usuario vería una pantalla de carga eterna en cada arranque. Room guarda los datos de la última consulta exitosa y los muestra de inmediato mientras la app actualiza en segundo plano. También permite usar las pantallas de consulta sin conexión a internet.
 
---
 
## Por qué Navigation Component
 
Manejar la navegación manualmente en Android es verboso y propenso a errores — el back stack, los argumentos entre pantallas y las transiciones hay que gestionarlos a mano. Navigation Component define todo el flujo de navegación en un solo archivo, garantiza que los argumentos entre pantallas sean tipados y seguros, y maneja el botón de retroceso automáticamente. Para ocho pantallas con flujos cruzados, esto ahorra tiempo y evita bugs.
 
---
 
## Por qué organizar el código por capa
 
Se eligió organizar los paquetes por capa (`ui/`, `viewmodel/`, `repository/`...) en lugar de por funcionalidad (`albums/`, `artists/`...) porque el equipo trabaja en paralelo. Cada integrante trabaja en su capa sin pisar el código del otro, reduciendo los conflictos al hacer merge. También facilita encontrar bugs — si el problema es de datos, se busca en `repository/`; si es visual, en `ui/`.
