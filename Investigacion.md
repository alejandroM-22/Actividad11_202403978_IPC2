El objetivo de esta sección es comprender los fundamentos conceptuales de la organización de datos en memoria y su posterior exposición a través de servicios web.

### 1. Estructuras de Datos Eficientes

#### Árboles Binarios de Búsqueda (ABB)
* Regla de ordenamiento: Para cada nodo, el hijo izquierdo debe contener un valor menor al nodo padre, y el hijo derecho debe contener un valor mayor.
* Desventaja con datos secuenciales (Degeneración): Cuando los datos se insertan en un orden estrictamente secuencial (por ejemplo: 1, 2, 3, 4, 5), el árbol no se balancea y crece hacia un solo lado. Esto causa un caso de degeneración en lista vinculada, lo que provoca que la complejidad de búsqueda pase de ser $O(\log n)$ a una eficiencia lineal de $O(n)$.

#### Árboles AVL
* **Definición de árbol auto-balanceado:** Es un árbol binario de búsqueda que mantiene su altura lo más pequeña posible de forma automática mediante operaciones de rotación cada vez que se insertan o eliminan elementos.
* **Factor de balanceo:** Se calcula restando la altura del subárbol derecho de la altura del subárbol izquierdo:
    $$Factor = Altura_{Izquierda} - Altura_{Derecha}$$
    Para mantener el equilibrio, este factor en cada nodo debe ser -1, 0 o 1.
* **Complejidad $O(\log n)$:** Debido a que el árbol asegura una estructura óptima y balanceada de forma estricta, la altura máxima del árbol está acotada logarítmicamente, garantizando que el peor de los casos para las operaciones de búsqueda, inserción y eliminación se mantenga siempre en $O(\log n)$.

---

### 2. Fundamentos de Web APIs

#### ¿Qué es una API y cómo funciona el modelo Cliente-Servidor?
Una API (Application Programming Interface) es una interfaz que permite la comunicación e intercambio de datos entre diferentes aplicaciones de software. 

En el **modelo Cliente-Servidor**, las responsabilidades están separadas:
* **La Petición (Request):** El cliente (en este caso, la extensión REST Client de VS Code) genera y envía una solicitud estructurada a través del protocolo HTTP hacia una URL específica, incluyendo un verbo HTTP, cabeceras y opcionalmente un cuerpo de datos (Body).
* **La Respuesta (Response):** El servidor (nuestra API en ASP.NET Core) procesa la información recibida y devuelve un mensaje de vuelta al cliente con un código de estado (como 200 OK o 201 Created) junto con los datos solicitados en formato JSON.

#### Verbos HTTP

| Verbo HTTP | Uso Correcto | ¿Es Idempotente? | Descripción Conceptual |
| :--- | :--- | :---: | :--- |
| **GET** | Recuperación de recursos. | **Sí** | Se utiliza únicamente para consultar o leer datos. Es idempotente porque realizar la misma petición de consulta varias veces consecutivas no modifica el estado de la aplicación ni altera la información en el servidor. |
| **POST** | Creación de nuevos recursos. | **No** | Se utiliza para enviar datos y generar un nuevo elemento en el servidor. No es idempotente porque si se envía la misma petición de creación varias veces, el servidor creará múltiples registros individuales e independientes. |

---




![Prueba GET](/imagen1.png)

![Prueba POST](/imagen2.png)

![Prueba GET Nuevo](/imagen3.png)