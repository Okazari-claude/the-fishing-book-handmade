# About the isometric tileset

The question behind this page: why this tile size and this file layout?

## Context

A first tileset for hand-drawn pixel art, limited to two colours, each as a slab
and as a block, as a check of the whole chain from image file to map.

## Choice made and reasons

- **32×32 images with a 32×16 ground diamond:** a quarter of the pixels of a
  64×64 image, so faster drawing.
- **One sheet for slabs and blocks:** the same region size for both, hence a
  single atlas source.

## Alternatives considered

- **64×64 images with a 64×32 ground diamond:** more room for detail, but more
  drawing work.

## See also

- [Tilesets](../reference/tilesets.md)
