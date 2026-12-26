# Pokédex · Detalles del proyecto

[← Volver al inicio](https://github.com/FrankUsqAbant/PokeAPI#readme) · [Abrir la Pokédex](https://frankusqabant.github.io/PokeAPI/)

Los 151 Pokémon de Kanto con modelos 3D que se mueven. Está hecha con HTML, CSS y JavaScript, sin frameworks.

## Qué se puede hacer

- **Buscar y filtrar:** por nombre, por número o por tipo, al instante.
- **Ver la ficha:** altura, peso, habilidades y estadísticas de combate, con su versión Shiny.
- **Mover las tarjetas:** al apuntar una, su Pokémon se anima y la tarjeta se inclina.
- **Cambiar de tema:** claro u oscuro. También se maneja con el teclado y respeta a quien pide menos movimiento.

## Por qué carga rápido

- **El 3D ya viene hecho:** cada modelo se dibujó una sola vez y la web muestra imágenes WebP animadas. El equipo de quien visita no calcula nada en 3D.
- **Los datos están en el repositorio:** `data/pokedex.json` trae los 151, así que no se consulta PokéAPI al cargar. Queda como respaldo.
- **Cada cosa a su tiempo:** la tarjeta quieta pesa unos 10 KB y su animación se descarga solo al apuntarla. Con ahorro de datos o conexión lenta, las animaciones del inicio se omiten.

## Qué hay aquí

```
index.html               la página
css/  js/                estilos e interacción
data/pokedex.json        datos de los 151
scripts/build_data.mjs   vuelve a crear esos datos
img/3d/                  Pokémon quietos y animados
docs/                    portada animada, foto y esta página
```

Las herramientas con las que se dibujaron los modelos ya no están en el repositorio; siguen en el historial, en el commit `0429161`.

## Verla en tu computadora

```bash
npx serve .
```

## Créditos y licencia

- **Datos:** [PokéAPI](https://pokeapi.co/).
- **Modelos 3D:** [Pokémon 3D API](https://github.com/Pokemon-3D-api/assets), con originales de terceros en Sketchfab.
- **Marcas:** Pokémon y sus personajes son de Nintendo, Game Freak y Creatures Inc. Este es un proyecto personal, sin fines comerciales.
- **Código:** licencia [MIT](../LICENSE).
