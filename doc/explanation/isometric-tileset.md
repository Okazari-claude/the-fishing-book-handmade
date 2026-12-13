# About the isometric tileset

The question behind this page: why this tile size and this file layout?

## Context

A first tileset for hand-drawn pixel art, limited to grass, water and one block,
as a check of the whole chain from image file to map.

## Choice made and reasons

- **64×32 ground diamond:** more room for detail than 32×16.
- **One image per tile height:** a single texture region size for each atlas
  source.
- **Flat colour templates as the tile images:** direct painting over them, with
  no TileSet change afterwards.
- **No template generator in the repository:** no risk of hand-drawn art
  overwritten by a later run.

## Alternatives considered

- **32×16:** faster drawing, but less detail.
- **Generated placeholder art:** an early result, but not hand-made.

## See also

- [Tilesets](../reference/tilesets.md)
