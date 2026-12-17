# Clínica Veterinaria Occivet

Sitio de una clínica veterinaria de Naranjo, Alajuela. Reúne servicios, horarios y ubicación con accesos a llamada, WhatsApp y consulta por formulario.

[Abrir demo](https://vet-sanfrancisco-naranjo.vercel.app) · [Vista móvil](docs/preview/mobile.jpg)

![Vista de Clínica Veterinaria Occivet](docs/preview/desktop.jpg)

## De la consulta al contacto

Los datos de la clínica y los enlaces de contacto se centralizan en [constants.ts](src/lib/constants.ts). [HoursLocation.tsx](src/components/HoursLocation.tsx) destaca el horario correspondiente al día de la semana.

En [Contact.tsx](src/components/Contact.tsx) el tipo de mascota se elige con controles de selección agrupados bajo una misma pregunta. La consulta se envía con Web3Forms. Si el envío falla, los campos conservan su contenido para volver a intentarlo.

**Tecnologías** · React, TypeScript, Tailwind CSS, Framer Motion y Vite.

## Desarrollo local

Con Node.js 24 y npm, ejecutá estos comandos desde la raíz del repositorio.

```sh
npm ci
npm run dev
```

## Verificación

La compilación incluye la comprobación de tipos. Para probar el formulario sin enviar consultas reales, simulá las respuestas de Web3Forms.

```sh
npm run build
npm run preview
```

## Créditos

Fotografías de muestra de Unsplash.
