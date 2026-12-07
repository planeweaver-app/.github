[English](README.md) · Español · [中文](README.zh-CN.md)

# Planeweaver

Planeweaver proyecta un mapa de batalla de D&D en una segunda pantalla —una
televisión, un proyector o un monitor de sobra— mientras el director de juego
mantiene la niebla, las fichas y las notas en el portátil. Es una aplicación de
escritorio que funciona sin conexión, escrita en Rust: no hacen falta cuenta,
nube ni red para jugar una sesión, y la vista de los jugadores es una copia
publicada, así que el proyector nunca muestra el documento de trabajo del DM.

Los repositorios son privados mientras el producto se termina; los nombres de
abajo dicen para qué sirve cada uno.

| Repositorio | Qué es |
|---|---|
| `planeweaver-core` | el núcleo compartido en Rust: el documento de mapa, la niebla de guerra, la lista de dibujo, el renderizador wgpu, el almacén y la frontera de extensiones |
| `planeweaver-desktop` | el cliente de escritorio: una ventana GPUI sobre esa proyección, con captura de plataforma, transmisión y empaquetado |
| `planeweaver-server` | un backend opcional y autoalojable, y el cliente web en WebAssembly; hoy un esbozo, y no hace falta para jugar |
| `planeweaver-mobile` | los compañeros de Android e iOS sobre el mismo núcleo mediante UniFFI; un esqueleto temprano |
| `planeweaver-extensions` | las muestras del SDK de invitado, el fixture de ABI y el catálogo de extensiones; una entrada por ahora |
| `planeweaver-landing` | el sitio web y la compilación del catálogo; privado y sin desplegar |

La plataforma web, los compañeros móviles y el catálogo de extensiones son
tempranos: el primero es un esbozo, el segundo no se ha ejecutado en un
dispositivo y el catálogo lista una muestra. El cliente de escritorio es el
producto que funciona hoy, y no necesita nada de eso.

## Estado

El cliente de escritorio funciona y su autor lo usa a diario. **Todavía no hay
nada publicado**: no se ha publicado ninguna versión, no hay descargas ni
paquete que instalar. Los repositorios son privados mientras el producto se
termina; esta página lo dirá cuando eso cambie.

## Licencia

Los repositorios de la aplicación son AGPL-3.0-or-later, cada uno con su propio
`LICENSE`. El SDK de invitado (`pw-extension-sdk`, en `planeweaver-core`) es
Apache-2.0, y el repositorio de extensiones también, para que una extensión de
terceros pueda conservar sus propios términos. Los gráficos son CC BY 4.0; su
aviso está en `assets/branding/README.md` del repositorio de escritorio. El
nombre Planeweaver y su icono siguen siendo marcas del proyecto.

Sigue el trabajo en los propios repositorios; no hay otro canal.
