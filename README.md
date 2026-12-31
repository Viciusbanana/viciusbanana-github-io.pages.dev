<div align="center">

# 🌐 Portfolio & CV Interactivo — Jose Bornes

**Web personal minimalista con escena 3D en Three.js, estética *liquid-glass* y pipeline automatizado de ofuscación y despliegue.**

[![Demo en vivo](https://img.shields.io/badge/Live_Demo-Cloudflare_Pages-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://viciusbanana-github-io.pages.dev)
![Three.js](https://img.shields.io/badge/Three.js-WebGL-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-Obfuscated_Build-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Security](https://img.shields.io/badge/AI_Crawlers-Blocked-16A34A?style=for-the-badge&logo=shield&logoColor=white)

[Arquitectura](#arquitectura-del-proyecto) · [Pipeline CI/CD](#flujo-de-seguridad-ofuscación-y-despliegue) · [Protección Anti-IA](#protección-frente-a-indexación-y-crawlers-de-ia)

</div>

---

## Arquitectura del Proyecto

Desarrollado desde cero sin frameworks pesados, separando el código fuente legible en la rama privada `main` de los artefactos compilados en producción:

| Archivo / Ruta | Rol | Descripción |
| :--- | :--- | :--- |
| `index.html` | **Estructura** | HTML5 semántico, metadatos para compartir y meta anti-IA. |
| `styles.css` | **Diseño** | Interfaz *liquid-glass*, responsive y transiciones GPU. |
| `app.js` | **Interfaz** | Ventanas, buscador, repositorios de GitHub, paletas y gestos táctiles. |
| `scene.js` | **Motor 3D** | Escena WebGL y físicas. Se carga después de la interfaz. |
| `vendor/`, `fonts/` | **Dependencias** | Three.js, marked, DOMPurify y fuentes con versión fija, sin CDN. |
| `cv-preview.webp` | **CV en móvil** | Imagen del PDF. El pipeline la regenera en cada push. |
| `cv.pdf` | **Currículum** | Documento PDF integrado en vista previa amplia. |
| `robots.txt`, `sitemap.xml` | **Buscadores** | Abiertos a Google; rastreadores de modelos de IA bloqueados. |
| `_headers` | **Cabeceras** | Directivas HTTP en Cloudflare (`X-Robots-Tag`, CSP y caché). |
| `deploy.yml` | **CI/CD** | Pipeline que minifica, ofusca y despliega cada push. |

---

## Flujo de Seguridad, Ofuscación y Despliegue

```text
  [ Rama privada: main ]
            │
            ▼ (git push)
  [ GitHub Actions (CI) ]
            │
            ├── HTML & CSS minificados
            ├── JS ofuscado (Base64 / Flow)
            └── robots.txt + _headers
            │
            ▼ (build)
  [ Rama pública: gh-pages ]
            │
            ▼ (deploy automático)
  [ Cloudflare Pages (*.pages.dev) ]
```
