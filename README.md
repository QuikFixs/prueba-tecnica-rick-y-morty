# 💡 React Native Technical Challenge – Trainee Level

¡Bienvenido/a! 👋  
Este desafío técnico forma parte del proceso de evaluación para la posición de **React Native Developer Trainee**.

El objetivo de esta prueba es evaluar tus conocimientos básicos de **React Native**, **Expo**, **Expo Router**, **TypeScript**, consumo de **APIs REST** y buenas prácticas de organización de código.

---

## 📱 Proyecto

### Nombre
**Rick & Morty Explorer**

Construirás una aplicación móvil que consuma la API pública de **Rick & Morty** para listar personajes y mostrar el detalle de cada uno.

🔗 API:

[https://rickandmortyapi.com/api/character](https://rickandmortyapi.com/api/character)

---

## 🛠️ Stack Técnico

- **Framework:** Expo (Managed Workflow)
- **Navegación:** Expo Router
- **Lenguaje:** TypeScript (obligatorio)
- **HTTP:** Fetch API o Axios
- **Listas:** FlatList
- **Estado:** useState / useEffect

---

## 🧹 Limpieza del Proyecto (Boilerplate)

El proyecto ya fue creado con `create-expo-app@latest` e incluye pantallas y archivos de ejemplo.

### Se espera que el candidato:

- Elimine las rutas, pantallas y componentes de ejemplo
- Elimine estilos y lógica no utilizada
- Deje el proyecto limpio y enfocado en el challenge
- Mantenga únicamente lo necesario para iniciar la app

⚠️ **Importante:**  
No se evalúa el boilerplate de Expo, sino tu capacidad para **organizar y construir la app desde cero**.

---

## 🗂️ Estructura Recomendada

Se recomienda organizar la lógica principal dentro de una carpeta `src/` y usar Expo Router para las rutas.

Ejemplo:

```txt
src/
 ├── app/                # Rutas de Expo Router
 │   ├── index.tsx       # Pantalla de listado
 │   └── character/
 │       └── [id].tsx    # Pantalla de detalle
 ├── components/         # Componentes reutilizables
 ├── services/           # Consumo de API
 ├── types/              # Tipos e interfaces TypeScript
 └── utils/              # Funciones auxiliares
````

* `App.tsx` debe delegar la navegación a Expo Router
* Las rutas deben definirse usando el sistema de archivos (`app/`)

---

## 🚀 Funcionalidades Requeridas

### 🏠 Pantalla Principal – Listado de Personajes

* Consumir el endpoint:

  ```
  https://rickandmortyapi.com/api/character
  ```
* Mostrar una lista de personajes con:

  * Imagen
  * Nombre
* Renderizar la lista usando **FlatList**
* Mostrar un **ActivityIndicator** mientras se cargan los datos
* Manejar errores básicos de red

---

### 👤 Pantalla de Detalle del Personaje

* Navegar al detalle usando rutas dinámicas de Expo Router (`[id].tsx`)
* Mostrar la siguiente información:

  * Status (Alive / Dead)
  * Species
  * Gender
  * Origin
* Permitir regresar a la pantalla anterior usando navegación del router

---

## 🧭 Navegación con Expo Router

* Usar `Link`, `router.push` o `router.back`
* Usar rutas dinámicas para el detalle del personaje
* Tipar correctamente los datos que se envían entre pantallas
* Evitar navegación imperativa innecesaria

---

## 🧩 TypeScript y Calidad

* Definir **interfaces o types** para:

  * Respuesta de la API
  * Entidad `Character`
* Tipar:

  * Props de componentes
  * Estados
  * Parámetros de rutas
* Evitar el uso de `any`

---

## 🎨 Estilos y UI

* Usar `StyleSheet.create`
* Mantener:

  * Texto legible
  * Espaciados consistentes
  * Tamaños de imagen uniformes
* Usar `SafeAreaView` para evitar conflictos con:

  * Notch
  * Barras del sistema

---

## ▶️ Cómo Ejecutar el Proyecto

1. Instalar dependencias:

   ```bash
   npm install
   ```

2. Iniciar el proyecto:

   ```bash
   npx expo start
   ```

3. Ejecutar en:

   * Expo Go
   * Emulador Android
   * Simulador iOS

---

## 📥 Entrega

* Repositorio **público en GitHub**
* Commits frecuentes y descriptivos
* Este archivo `README.md` debe estar presente y actualizado

---

## ⚖️ Criterios de Evaluación

* 📁 Organización del proyecto (`src/`, rutas claras)
* 🧭 Uso correcto de Expo Router
* 🔄 Manejo de estado y efectos
* 🔐 Uso efectivo de TypeScript
* 🧠 Claridad y simplicidad del código
* 📝 Capacidad para seguir instrucciones

---

## 💬 Notas Finales

Puedes documentar decisiones técnicas importantes mediante:

* Comentarios en el código
* Mensajes de commit

Si tienes dudas durante el desarrollo, **preguntar también es parte del proceso**.

---

¡Mucho éxito y feliz coding! 🚀

## ⭐ Bonus – Paginación / Infinite Scroll (Opcional)

Implementa carga paginada de personajes usando el `info.next` de la API o el parámetro `page`.

✅ Requerimientos sugeridos:

- Cargar la **primera página** al iniciar.
- Implementar **infinite scroll** con `FlatList` usando `onEndReached`.
- Mostrar un **loading footer** (ActivityIndicator) mientras se cargan más resultados.
- Evitar llamadas duplicadas:
  - usar un flag `isFetchingMore`
  - y controlar que exista `nextPage` antes de pedir más
- Al llegar al final (cuando `info.next` sea `null`), no seguir solicitando datos.

📌 Pistas de API:
- Endpoint con paginación:

[https://rickandmortyapi.com/api/character?page=2](https://rickandmortyapi.com/api/character?page=2)

- La respuesta incluye:
- `info.next` (URL de la próxima página o `null`)
- `info.pages` (cantidad total de páginas)

🎯 Lo que se evalúa en el bonus:
- Manejo correcto de estados (`loading`, `loadingMore`, `error`)
- Correcta concatenación de resultados (append a la lista)
- Buen rendimiento y control de `onEndReached`

