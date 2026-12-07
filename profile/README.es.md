[English](README.md) · Español · [中文](README.zh-CN.md)

# Planeweaver

La mesa, el mapa, los personajes y las notas en un mismo sitio — y cada
jugador con su propia ficha en la mano.

Planeweaver se está construyendo para el director de juego que prepara una
sesión de rol y quiere que la mesa sea parte del juego. El mapa va al
proyector. La niebla de guerra se pinta, no se vuelve a dibujar a mano. Los
personajes, las notas y la campaña se quedan en un solo sitio en lugar de
repartirse entre cuatro pestañas y una carpeta llamada `sesión 3 (final)`. Y
cada jugador, con su propio teléfono, tiene su propia ficha de personaje:
sus conjuros, sus notas, su ficha en el mapa compartido.

Está escrito íntegramente en Rust, sin conexión primero, sin cuenta y sin
nube. La imagen de los jugadores es una **instantánea publicada** del
documento, así que el proyector nunca muestra la copia de trabajo del
director.

![El cliente de escritorio de Planeweaver sobre un mapa de batalla, con la niebla pintada y el grupo sobre el mapa](media/desktop-client.png)

## Dónde está hoy

**El cliente de escritorio funciona.** Su autor lo usa a diario, y hace la
parte que más importa en una mesa:

- un mapa de batalla, proyectado a una segunda pantalla, un televisor o un
  receptor Chromecast;
- niebla de guerra de verdad, pintada con un pincel y guardada como una
  cuadrícula de celdas;
- fichas que llevan la imagen, la etiqueta y el tamaño de su personaje;
- una vista de jugadores que es una instantánea publicada: la niebla
  opaca, el mapa inexplorado completamente negro y las fichas que los
  jugadores pueden ver —las demás no están en la pantalla—;
- campañas con sus mapas, personajes y notas en una misma carpeta;
- sin cuenta, sin nube y sin red para jugar una sesión.

El resto de la plataforma —el compañero móvil, el cliente web y las
sesiones en línea— es lo que se está construyendo ahora.

![La plataforma Planeweaver: el portátil del director, el proyector, el teléfono de cada jugador y una sesión en línea, todo sobre un mismo núcleo](media/platform.png)

## Los repositorios

Los repositorios son privados mientras el producto esté terminado, así que
aquí se listan sus nombres en lugar de enlazarlos. Cada uno tiene su propio
README, en inglés, español y chino.

| Repositorio | Qué es |
|---|---|
| `planeweaver-core` | el núcleo de Rust compartido: el documento del mapa, la niebla de guerra, la lista de dibujo, el renderizador wgpu, el almacén y la frontera de las extensiones |
| `planeweaver-desktop` | el cliente de escritorio: una ventana GPUI sobre esa proyección, con captura de plataforma, transmisión y empaquetado |
| `planeweaver-server` | un backend opcional y autoalojable y el cliente web WebAssembly; un stub hoy, y no hace falta para jugar |
| `planeweaver-mobile` | los compañeros de Android e iOS sobre el mismo núcleo mediante UniFFI; un andamiaje temprano |
| `planeweaver-extensions` | las muestras del SDK para invitados, el fixture de la ABI y el catálogo de extensiones; una entrada por ahora |
| `planeweaver-landing` | el sitio web y la compilación del catálogo; privado, y sin desplegar |

El cliente de escritorio no necesita a ninguno de los demás para jugar una
sesión. El cliente web, los compañeros móviles y el catálogo de extensiones
son recientes: el primero es un stub, el segundo no se ha ejecutado en un
dispositivo y el catálogo lista una muestra.

## Estado

**Todavía no hay nada publicado.** No se ha publicado ninguna release, no hay
descargas ni paquete que instalar, y los repositorios son privados mientras
el producto esté terminado. Esta página lo dirá cuando eso cambie.

## Licencia

Los repositorios de la aplicación son AGPL-3.0-or-later, cada uno con su
propio `LICENSE`. El SDK para invitados (`pw-extension-sdk`, en
`planeweaver-core`) es Apache-2.0, y el repositorio de extensiones también,
para que una extensión de terceros pueda conservar sus propias condiciones.
Los gráficos son CC BY 4.0; su aviso está en
`assets/branding/README.md` en el repositorio del escritorio. El nombre
Planeweaver y su icono siguen siendo marcas del proyecto.

Sigue el trabajo en los propios repositorios; no hay otro canal.
