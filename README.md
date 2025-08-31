# WebSocket Client - Chat Application

Un cliente de chat en tiempo real desarrollado con TypeScript, Vite y Socket.IO que se conecta a un servidor WebSocket con autenticación JWT.

## Características

- **Conexión en tiempo real** con WebSocket usando Socket.IO
- **Autenticación JWT** para conexiones seguras
- **Chat en tiempo real** con múltiples usuarios
- **Lista de clientes conectados** en tiempo real
- **TypeScript** para optimización de tipos y retornos

## Tecnologías

- **TypeScript** - Lenguaje de programación
- **Vite** - Herramienta de construcción y desarrollo
- **Socket.IO Client** - Cliente WebSocket
- **HTML5 & CSS3** - Interface de usuario

## Requisitos

- Node.js (versión 16 o superior)
- npm o yarn
- Servidor WebSocket compatible (puerto 3000 por defecto)

## Instalación

1. Clona el repositorio:
```bash
git clone <url-del-repositorio>
cd 05-ws-client
```

2. Instala las dependencias:
```bash
npm install
```

3. Inicia el servidor de desarrollo:
```bash
npm run dev
```

4. Abre tu navegador en `http://localhost:5173`

## Funciones

1. **Ingresa tu JWT Token** en el campo correspondiente
2. **Haz clic en "Connect"** para conectarte al servidor
3. **Envía mensajes** usando el formulario de chat
4. **Ve los usuarios conectados** en la lista de clientes

## Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run preview` - Previsualiza la aplicación construida

## Configuración del Servidor

El cliente se conecta por defecto a `http://localhost:3000`. Para cambiar la URL del servidor, modifica la configuración en `src/socket-client.ts`:

```typescript
const manager = new Manager('http://tu-servidor:puerto/socket.io/socket.io.js', {
    extraHeaders: {
        authentication: token
    }
});
```
