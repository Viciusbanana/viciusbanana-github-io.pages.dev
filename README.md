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
| `index.html` | **Estructura** | Semántica HTML5, carga de Three.js, sanitización con `DOMPurify` y metaetiquetas anti-indexación. |
| `styles.css` | **Diseño** | Interfaz *liquid-glass*, diseño responsive y transiciones visuales. |
| `app.js` | **Motor 3D & Lógica** | Escena WebGL en Three.js, físicas interactivas, cambios dinámicos de paleta y renderizado seguro. |
| `cv.pdf` | **Currículum** | Documento descargable integrado en la interfaz. |
| `robots.txt` | **Control de Bots** | Bloqueo explícito de rastreadores oficiales de modelos de IA. |
| `_headers` | **Cabeceras HTTP** | Directivas de servidor aplicadas en el borde de Cloudflare (`X-Robots-Tag`). |
| `.github/workflows/deploy.yml` | **Automatización** | Pipeline CI/CD que minifica, ofusca y despliega cada cambio. |

---

## Flujo de Seguridad, Ofuscación y Despliegue

```text
  [ Rama privada: main ] ──(git push)──▶ [ GitHub Actions (CI) ]
                                                  │
                  ┌───────────────────────────────┼───────────────────────────────┐
                  ▼                               ▼                               ▼
       HTML & CSS Minificados          JS Ofuscado (Base64/Flow)       robots.txt + _headers
                  │                               │                               │
                  └───────────────────────────────┼───────────────────────────────┘
                                                  ▼
                                      [ Rama pública: gh-pages ]
                                                  │
                                       (Despliegue automático)
                                                  ▼
                              [ Cloudflare Pages (*.pages.dev) ]
