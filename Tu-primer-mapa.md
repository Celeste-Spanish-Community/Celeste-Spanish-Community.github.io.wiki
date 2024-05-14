Este tutorial consiste en crear un mapa personalizado muy simple, y prepararlo para que esté listo para ser publicado.

Esta página asume que ya has configurado [Everest](https://everestapi.github.io).

# Requisitos de software
Instalar [Lönn](https://github.com/CelestialCartographers/Loenn) mediante Olympus o descargando y extrayendo la [última versión de GitHub](https://github.com/CelestialCartographers/Loenn/releases).

# Preparar el mod
Para empezar, abre la carpeta de tu instalación de Celeste. Si no sabes cual es, abre Olympus, pulsa en `Manage`, debajo de `Installations`.

Allí podrás pulsar en el botón `Browse` sobre tu instalación de Celeste para abrir su carpeta. Una vez dentro, busca una llamada carpeta llamada `Mods`.

Cuando estés dentro, ya podemos comenzar. Crea estas carpetas con la siguiente estructura.
```
- MiModDeEjemplo
  - Maps
    - MiNombre
      - MiModDeEjemplo
```
Al lado de la carpeta `Maps` debes crear un archivo llamado `everest.yaml` con este contenido:
```yaml
- Name: MiModDeEjemplo
  Version: 1.0.0
  Dependencies:
  - Name: Everest
    Version: 1.4771.0
```
Este archivo se usa para decirle a Everest el nombre de nuestro mod, así como su versión y otros mods adicionales que necesitará para funcional (llamados **dependencias**)

**TODOS LOS MODS DEBEN TENER A EVEREST COMO DEPENDENCIA**. Para ello, en el apartado de `Version:`, debes colocar tu versión de Everest (probablemente / recomendable que sea la última). Para saberla, puedes abrir Olympus y pulsar en `Manage`, debajo de `Installations`, como antes. Ahí verás tu versión de Everest, en un formato así: `Celeste {VersiónDelJuego}-{fna/xna} + Everest {VersiónDeEverest}-información-extra`. Es decir, que en Olympus se verá así: `Celeste 1.4.0.0-fna + Everest **1.4771.0**-azure-c7350`.

Por lo tanto, nuestro `everest.yaml` será así:
```yaml
- Name: MiModDeEjemplo
  Version: 1.0.0
  Dependencies:
  - Name: Everest
    Version: tu.version.actual
```
Si tu versión es diferente a la que aparece aquí, cambiala por la tuya.

# Preparando Lönn