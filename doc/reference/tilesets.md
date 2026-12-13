# Tilesets

Isometric tiles of the project, with their templates and demo scene.

**Location:** `res://assets/tilesets/base.tres`

## Properties

| Name | Value |
|---|---|
| Tile shape | Isometric |
| Tile layout | Diamond Down |
| Tile size | 64×32 |
| Physics layers | 1 |
| Texture filter (project setting) | Nearest |

## Tiles

| Source | Image | Atlas coordinates | Region | Texture origin | Collision | Tile |
|---|---|---|---|---|---|---|
| 0 | `ground.png` | (0, 0) | 64×32 | (0, 0) | none | grass |
| 0 | `ground.png` | (1, 0) | 64×32 | (0, 0) | full diamond | water |
| 1 | `blocks.png` | (0, 0) | 64×64 | (0, 16) | full diamond | block |

## Demo scene

`res://scenes/tileset_demo.tscn`

| Node | Type | Content |
|---|---|---|
| `TileSetDemo` | `Node2D` | Y sort enabled |
| `Ground` | `TileMapLayer` | grass and water, Z index -1 |
| `Objects` | `TileMapLayer` | blocks, Y sort enabled |
| `Camera` | `Camera2D` | zoom ×2 |

## See also

- [About the isometric tileset](../explanation/isometric-tileset.md)
- [How to create an isometric tileset](../how-to/create-an-isometric-tileset.md)
