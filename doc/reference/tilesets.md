# Tilesets

Isometric tiles of the project, with the scene that uses them.

**Location:** `TileSet` embedded in `res://scenes/Main.tscn`

## Properties

| Name | Value |
|---|---|
| Tile shape | Isometric |
| Tile layout | Diamond Down |
| Tile size | 32×16 |
| Texture region size | 32×32 |
| Physics layers | 0 |
| Texture filter (project setting) | Nearest |

## Tiles

Image: `res://assets/tilesets/ground-block-Sheet.png` (128×64).

| Source | Atlas coordinates | Drawn area in the region | Texture origin | Tile |
|---|---|---|---|---|
| 0 | (0, 0) | 32×24, bottom | (0, 0) | green slab |
| 0 | (1, 0) | 32×32 | (0, 0) | green block |
| 0 | (0, 1) | 32×24, bottom | (0, 0) | blue slab |
| 0 | (1, 1) | 32×32 | (0, 0) | blue block |

## Main scene

`res://scenes/Main.tscn`

| Node | Type | Content |
|---|---|---|
| `Main` | `Node2D` | root |
| `TileMapLayer` | `TileMapLayer` | painted tiles |
| `Camera2D` | `Camera2D` | default settings |

## See also

- [About the isometric tileset](../explanation/isometric-tileset.md)
- [How to create an isometric tileset](../how-to/create-an-isometric-tileset.md)
