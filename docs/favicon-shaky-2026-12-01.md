# Favicon de Shaky

SharkPass utiliza la cabeza de su mascota Shaky como favicon. Se conserva el logotipo del sitio y los iconos de la PWA de ingreso.

## Arte y procedencia

Referencia: `public/media/sharkcaribe-mascota-card-2026.webp`, arte existente de la mascota. La extracción se generó con la herramienta integrada Imagegen, en modo de edición con referencia y fondo transparente. No se utilizó una API adicional ni se guardaron credenciales. El original generado se conserva fuera del repositorio; la versión de 512 px queda en `public/brand/shaky-icon-512-v1.png`.

Prompt utilizado:

> Use case: background-extraction. Asset type: production favicon master for SharkPass. Input image is the exact identity reference and extraction target for Shaky, the existing friendly 3D shark mascot. Extract ONLY Shaky's head with its small top dorsal fin and the short fins/cheeks at either side of the head. Preserve the exact character: charcoal gray upper head, warm cream muzzle, large glossy black eyes, curved dark eyebrows, small friendly toothy smile, the existing proportions, face and premium soft 3D texture. Remove all background, lighting halo, grid, body, suit, arms, hands, ticket, tail, shoes, letters and logos. Do not redesign the mascot, do not introduce a different shark. Make a clean square icon composition: isolated head centered, crown fin entirely visible, head occupies about 88–92% of the square, enough transparent margin so no fin is clipped. Real transparent RGBA background, crisp antialiased silhouette, no white matte, no circular backing, no border, no added text, no shadow outside the head. The face must remain recognizable at 32 and 16 pixels. One single icon, no preview sheet, no device mockup.

Las variantes PNG de 32, 48, 180 y 512 px y el ICO de 16/32/48 px se obtienen por reducción Lanczos y conversión de formato con Pillow. Todas conservan transparencia. Los enlaces PNG llevan un nombre versionado y el ICO un parámetro de versión para reducir problemas de caché del favicon anterior.

## Alcance

- `public/index.html`: favicon y Apple touch icon.
- `src/server.mjs`: rutas explícitas para servir los archivos con el tipo MIME adecuado.
- Sin cambios de pagos, inventario, cuentas, datos ni migraciones.

## Validación

- `npm run check`: 102 pruebas aprobadas.
- `npm run build`: exportación Expo completada.
- Imagen Docker construida y comprobación HTTP de sus rutas de iconos.
- Revisión visual del arte transparente y verificación de tamaños y canales alfa.
- Impeccable detectó seis advertencias de diseño preexistentes en la página (espaciado, tipografía, etiquetas y sombras), fuera del alcance del favicon. No se modificó el diseño de la página.
