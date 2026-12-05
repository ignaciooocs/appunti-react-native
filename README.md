# Appunti — App móvil

App de notas personales para Android e iOS, hecha con Expo y React Native.

La API que usa está en **[backend-appunti](https://github.com/ignaciooocs/backend-appunti)**. Se necesitan las dos para probar la app completa.

> Proyecto de aprendizaje de 2022.

---

## Qué hace

| Pantalla | Qué resuelve |
|---|---|
| Login · Registro | Formularios validados con Formik y Yup. La sesión queda guardada en el teléfono con AsyncStorage. |
| Inicio | Lista de notas con buscador. |
| Nota | Detalle con fechas de creación y edición, y opciones para editarla o borrarla. |
| Crear | Nueva nota, con la opción de marcarla como importante. |
| Perfil | Cerrar sesión y borrar la cuenta. |

La navegación usa React Navigation: pestañas inferiores (Inicio, Crear, Perfil) con un stack por sección.

---

## Stack

Expo SDK 47 · React Native 0.70 · React Navigation 5 · Formik + Yup · Axios · AsyncStorage · Context API

---

## Cómo correrlo

**Requisitos:** Node 16+ y la API corriendo (ver [backend-appunti](https://github.com/ignaciooocs/backend-appunti)).

```bash
npm install
npx expo start
```

La configuración vive en un archivo `keys.js` en la raíz, que está en `.gitignore`. Hay que crearlo:

```js
// keys.js
export const BASE_URL = 'http://192.168.x.x:3001/api' // IP de tu equipo en la red local
export const STORAGE = 'appunti-user'                 // clave de AsyncStorage para la sesión
```

Desde un teléfono físico, `localhost` no apunta a tu computador: hay que usar su IP en la red local.

---

## Estado

Se conserva como quedó a comienzos de 2023. Usa Expo SDK 47 y la app Expo Go de las tiendas solo abre proyectos del SDK más reciente, así que para correrlo hoy hay que actualizar el SDK o generar un build propio.
