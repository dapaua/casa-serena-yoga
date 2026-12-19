# Casa Serena · Yoga y bienestar

Página web de una sola página para un negocio de yoga, talleres de bienestar y retiros.
Es una **versión de prueba**: el nombre, la persona (Marta Vidal), los textos y los
enlaces de contacto son inventados, a la espera de perfilarlos con los datos reales.

Pensada primero para el teléfono (con barra fija de WhatsApp / Instagram) y
responsive para escritorio. Sin formularios: el contacto es solo por WhatsApp e Instagram.

## Ficheros

| Fichero | Qué es |
|---|---|
| `index.html` | Todo el contenido y las secciones: portada, el espacio, servicios, quién soy y contacto |
| `styles.css` | Colores, tipografía, responsive y animaciones |
| `script.js` | Aparición suave de las secciones al hacer scroll |

Sin dependencias ni compilación: HTML, CSS y JavaScript tal cual.

## Verla en local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python3 -m http.server 8000
# y abre http://localhost:8000
```

## Publicarla con GitHub Pages

1. En GitHub, entra en este repositorio → **Settings** → **Pages**.
2. En «Build and deployment», Source: **Deploy from a branch**.
3. Branch: `main`, carpeta `/ (root)`. Pulsa **Save**.
4. En uno o dos minutos la web estará en
   `https://dapaua.github.io/casa-serena-yoga/`.

Cada cambio que se suba a `main` actualiza la web automáticamente.

> Nota: con el plan gratuito de GitHub, Pages solo funciona si el repositorio
> es público. Por eso este repo es público.

## Pendiente de sustituir por datos reales

- [ ] Nombre del negocio y de la persona (ahora «Casa Serena» / «Marta Vidal»)
- [ ] Número de WhatsApp: buscar `34600000000` en `index.html` (aparece 2 veces)
      y poner el número real en formato internacional, sin `+` ni espacios
- [ ] Usuario de Instagram: buscar `casa.serena.yoga` en `index.html` (2 veces)
- [ ] Fotos reales: los huecos «Foto del espacio» y «Foto de Marta» en
      `index.html` están marcados con la clase `photo-placeholder`
- [ ] Horarios, precios y fechas reales de talleres y retiros
- [ ] Dirección / localidad, si se quiere mostrar
