# Morelia & Rubén — invitación de boda

Proyecto Vue 3 + Composition API + TypeScript + Vite, recreado a partir del screenshot facilitado.

## Arrancar en local

```bash
npm install
npm run dev
```

## Añadir el vídeo

En `src/App.vue`, busca:

```ts
const videoUrl = ref('')
```

Pega la URL pública del vídeo entre las comillas. El reproductor vertical aparecerá automáticamente. También puedes sustituir el bloque `.video-placeholder` por tu propio `<video>` o iframe.

## Botones incluidos

- **Cómo llegar** → Google Maps · Restaurante Barceloneta.
- **Invitados de Rubén** → Google Sheets, pestaña `gid=0`.
- **Invitados de Lia** → Google Sheets, pestaña `gid=440371775`.

Los tres enlaces se abren en una pestaña nueva. Si cambias los enlaces en el futuro, están agrupados en el objeto `links` al principio de `src/App.vue`.

## Compilar para publicar

```bash
npm run build
```

El resultado se genera en `dist/`, listo para desplegar en Netlify.
