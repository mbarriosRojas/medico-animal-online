# 🐾 Médico Animal Online - Landing Page

Landing page de alta conversión para **Médico Animal Online**, una plataforma integral de telemedicina y bienestar veterinario.

## 🚀 Tecnologías

- [Astro](https://astro.build/) - Framework web estático
- HTML5 semántico
- CSS moderno con variables, Grid y Flexbox
- TypeScript

## 📋 Requisitos Previos

- Node.js 18+ 
- npm o pnpm

## 🛠️ Instalación

```bash
# Instalar dependencias
npm install
```

## 💻 Comandos Disponibles

| Comando                | Acción                                           |
| :--------------------- | :----------------------------------------------- |
| `npm install`          | Instala las dependencias                         |
| `npm run dev`          | Inicia servidor de desarrollo en `localhost:4321`|
| `npm run build`        | Construye el sitio estático en `./docs`          |
| `npm run preview`      | Previsualiza el build localmente                 |
| `npm run astro ...`    | Ejecuta comandos de Astro CLI                    |

## 🏗️ Estructura del Proyecto

```
/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── Services.astro
│   │   ├── Benefits.astro
│   │   ├── HowItWorks.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── BaseLayout.astro
│   └── pages/
│       └── index.astro
├── astro.config.mjs
├── package.json
└── tsconfig.json
```

## 🎨 Características

- ✅ Diseño responsive (mobile-first)
- ✅ HTML5 semántico
- ✅ CSS con variables personalizadas
- ✅ Grid y Flexbox para layouts
- ✅ Optimizado para GitHub Pages
- ✅ Rendimiento optimizado
- ✅ SEO-friendly

## 📦 Despliegue en GitHub Pages

El proyecto está configurado para desplegarse automáticamente en GitHub Pages:

1. El directorio de salida está configurado en `/docs`
2. Asegúrate de habilitar GitHub Pages en la configuración del repositorio
3. Selecciona la rama principal y la carpeta `/docs`

Para construir:

```bash
npm run build
```

Esto generará los archivos estáticos en la carpeta `/docs`.

## 🌐 Secciones de la Landing Page

1. **Hero** - Llamada a la acción principal con estadísticas
2. **Servicios** - Catálogo completo de servicios ofrecidos
3. **Beneficios** - Ventajas de usar la plataforma
4. **Cómo Funciona** - Proceso paso a paso
5. **Contacto** - Formulario de contacto y métodos alternativos

## 📱 Responsividad

La landing page está optimizada para:
- 📱 Móviles (< 768px)
- 💻 Tablets (768px - 1024px)
- 🖥️ Desktop (> 1024px)

## 🎯 SEO

- Meta tags optimizados
- Estructura semántica HTML5
- URLs amigables
- Sitemap automático (generado por Astro)

## 📝 Licencia

© 2026 Médico Animal Online. Todos los derechos reservados.
