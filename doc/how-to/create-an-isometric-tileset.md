# How to create an isometric tileset

This guide shows how to draw isometric tiles and set them up as a `TileSet` in
Godot 4.8 when you need to paint an isometric map.

Project sizes (32×16 px ground diamond, 32×32 px images): see the
[tileset reference](../reference/tilesets.md).

## Prerequisites

- Godot 4.8 with the project open.
- An image editor that handles transparent PNG files, such as Aseprite or Krita.

## Steps

### Draw the tiles

1. Draw each ground tile as a diamond with a 2:1 ratio, for example 32×16 px.
   In pixel art, draw the edges by moving 2 px across for every 1 px down.
2. For raised tiles (blocks, rocks, piers), keep the same width and add height,
   for example 32×32 px, with the base diamond at the **bottom** of the image.
3. Lay the tiles out on a regular grid in a transparent PNG. Images of the
   same region size can share one sheet.

### Set up the TileSet

4. Add a `TileMapLayer` node to the scene.
5. In the Inspector, set **Tile Set** to a new `TileSet`, then set:
   - **Tile Shape**: `Isometric`
   - **Tile Layout**: `Diamond Down`
   - **Tile Size**: `32 × 16`, the size of the ground diamond, not of the image
6. Open the **TileSet** panel at the bottom of the editor, drag the PNG into it
   and accept the automatic creation of tiles. Set the tile size before this
   step.
7. If the image holds raised tiles:
   1. Set **Texture Region Size** on the atlas source to `32 × 32`.
   2. Select the tiles and set **Texture Origin** to `(0, 8)`, so that the
      texture moves up and its base sits on the grid cell.
8. Paint the map from the **TileMap** panel.

### Sort by depth

9. Enable **Y Sort Enabled** (under **CanvasItem > Ordering**) on every
   `TileMapLayer` that must be depth sorted and on their parent node.
10. Put the characters under the same parent, so that they pass in front of and
    behind raised tiles.
11. If a tile sorts wrongly, adjust its **Y Sort Origin**.

Use one layer for the ground and another for raised objects.

### Keep pixel art sharp

12. In **Project > Project Settings > Rendering > Textures**, set
    **Default Texture Filter** to `Nearest`.

### Add collisions

13. In the `TileSet` resource, add an element under **Physics Layers**.
14. In the **TileSet** panel, select a tile that blocks movement and draw its
    polygon in the **Physics Layer** section. Press `F` for a default shape.

## Check the result

Paint a few ground tiles and one raised block, then run the scene:

- The diamonds meet without gaps or overlaps.
- The base of the block covers exactly one ground cell. If it does not, adjust
  **Texture Origin**.
- A character passes behind the block when above it and in front of it when
  below it.

## See also

- [Using TileSets](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilesets.html) (Godot documentation)
- [Using TileMaps](https://docs.godotengine.org/en/stable/tutorials/2d/using_tilemaps.html) (Godot documentation)
