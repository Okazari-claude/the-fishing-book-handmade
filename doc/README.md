# The Fishing Book Handmade documentation

This documentation follows the [Diátaxis](https://diataxis.fr/) method, which separates four types of content according to the reader's need.

| Section | The reader wants to… | The page… |
|---|---|---|
| [Tutorials](tutorials/README.md) | learn | guides them step by step to a first success |
| [How-to guides](how-to/README.md) | get a task done | gives the steps to a precise goal |
| [Reference](reference/README.md) | check a piece of information | states the facts without commenting on them |
| [Explanation](explanation/README.md) | understand | gives the context and the reasons |

## Where does a page go?

Two questions are enough (the Diátaxis "compass"):

| If the content informs… | and serves… | it is… |
|---|---|---|
| action | learning | a tutorial |
| action | work | a how-to guide |
| knowledge | work | a reference page |
| knowledge | learning | an explanation |

A page that falls into two of these is split into two pages, linked to each other.

## Adding a page

1. Choose the section with the compass.
2. Copy the matching template from [`_templates/`](_templates/) into the section folder.
3. Name the file in lowercase with hyphens: `add-a-fish.md`.
4. Add a link to the page in the section's `README.md`.

> The `.gdignore` file stops Godot from importing the contents of this folder.
