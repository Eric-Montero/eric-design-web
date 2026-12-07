---
name: getdesign-referencias
description: Traer un DESIGN.md de referencia (getdesign.md, ~500 estilos de sitios conocidos) para inspirar el estilo visual de una demo o página de NovaPage antes de diseñarla. Usar cuando Eric pida "un estilo como X", referencias visuales, o antes de una demo nueva que necesite dirección de arte.
---

# Referencias de estilo con getdesign.md

getdesign.md publica archivos DESIGN.md (colores, tipografía, espaciado, componentes, movimiento) que describen el look de sitios conocidos. Son **inspiración**, no plantillas para copiar.

## Uso

1. Ver los estilos disponibles (gratis, vía npm):
   `npx -y getdesign@latest list`
2. Traer uno a una carpeta temporal (NO a la raíz del repo, para no pisar nada):
   `npx -y getdesign@latest add <slug> --out /tmp/claude-0/s/<sesion>/scratchpad/refs/<slug>.md`
3. Leer el archivo y sacar solo principios: proporción de colores, escala tipográfica, ritmo de espaciado, forma de botones, densidad.
4. Diseñar la demo con identidad propia del negocio (ficticio o del cliente).

## Reglas de NovaPage

- Nunca copiar nombre, logo, colores exactos de marca ni textos de la marca de referencia: la demo debe verse original.
- Para negocios de comida o delivery sirven: `uber`, `starbucks`, `todoist`, `airbnb`. Para salones y barberías de lujo: `ysl`, `sketch`, `svelte` (editorial). Para tecnología: `vercel`, `stripe`, `supabase`.
- Las demos siguen siendo un solo HTML, con fuentes e imágenes propias del repo, `noindex` y la etiqueta "demo con datos de ejemplo".
