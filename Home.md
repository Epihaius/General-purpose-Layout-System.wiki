## Introduction

The provided layout system allows any kind of objects that can be given a position and a size to be easily laid out in an intuitive manner. It just needs to be told how those objects should be aligned and sized, relative to each other and to the available space, and what the minimum distances between them should be. These relationships are then maintained, no matter how the sizes of those objects are changed or how the total available size is changed.


## Overview

This layout system makes use of two basic classes: the [`Primitive`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive) class and the [`Sizer`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer) class.

The Primitive class is a more or less "abstract" class for representing the objects to be added to the layout system. It is meant to be modified or subclassed; specifically, its [`set_pos`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#set_pospos-int-tuple-1) and [`set_size`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#set_sizesize-int-tuple--int-tuple) methods might have to be adapted to apply the correct position and size to the actual object. Other code that deals directly with the object's position and size might also need to be adjusted.
If the layout system is applied to an existing GUI system for instance, then it could be said that the Primitive class is the "glue" between that GUI system and the layout system.

```python
from primitive import Primitive

# create a Primitive instance, 30 units wide and 10 units high
prim = Primitive((30, 10))
```

The Sizer class is responsible for computing the layout. All objects that are part of the layout need to be added to a sizer via a Primitive instance.

Sometimes it can be useful to have a sizer with a minimum size, regardless of its contents. For this purpose, a sizer can be given a "default size", i.e. its minimum size without containing any objects:

```python
sizer.default_size = (width, height)
```

When a layout is complete or edited, or the minimum size of a primitive has changed, `update` needs to be called on the "main" sizer (the one containing all other sizers and primitives) to update the layout:

```python
from sizer import Sizer
from primitive import Primitive

...
main_sizer = Sizer("vertical")
...
# Build the layout
...
available_size = (200, 100)
main_sizer.update(available_size)
```


### Adding and removing objects

Three types of objects can be added to a sizer:
* Primitive class instances;
* `(width, height)` size tuples (to add empty space);
* other (sub-)sizers.

When objects are added, the sizer "grows" in a certain direction: either horizontally (left to right) or vertically (top to bottom).

The grow direction is passed into the Sizer constructor as first argument: `"horizontal"` or `"vertical"`.

```python
# create a horizontally growing sizer
sizer = Sizer("horizontal")
# create a Primitive instance
prim = Primitive((30, 10))
# create a vertical sub-sizer
subsizer = Sizer("vertical")
# add the primitive to the horizontal sizer...
sizer.add(prim)
# ...followed by some empty space...
sizer.add((20, 0))
# ...to separate it from the sub-sizer
sizer.add(subsizer)
```

Objects can also be inserted into a sizer, by specifying an integer for the `index` parameter of the [`add`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#addobj-primitivesizerint-tuple-proportions-float-tuple-alignments-str-tuple-borders-int-tuple-index-int--sizercell) method (the default value is `None`, to indicate that the object should simply be appended):

```python
# insert a primitive before the third object in the sizer
sizer.add(prim, index=2)
```

When an object is added to a sizer, a "cell" is created to hold it. This is an instance of a special [`SizerCell`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell) class, which is dedicated to managing certain sizer-related properties associated with the object. This class also serves as an abstraction of the three types of objects that can be added to a sizer, so they can be handled in the same way.  
A Primitive or Sizer instance keeps a reference to the SizerCell that it's inside of.  
Although objects can't be retrieved from a sizer directly, their cells can. An object itself can then be retrieved from its cell.

```python
# retrieve the third cell in the sizer
sizer_cell = sizer.cells[2]

# do something with the object in the cell, but only if it's a primitive
# (and not a size or sub-sizer)
if sizer_cell.type == "primitive":
    prim = sizer_cell.object
    ...
```

The `add` method itself also returns the cell that it creates:

```python
# keep a reference to the cell created for the object when adding it to the sizer
cell = sizer.add(widget)
```

Some primitives might have other primitives attached to them, forming a hierarchy. To have these "child primitives" controlled by the layout system as well, the sizer they need to be added to has to be assigned to the "parent primitive", instead of being made a sub-sizer of another sizer:

```python
parent_prim = Primitive(size)
children_sizer = Sizer("vertical")
parent_prim.sizer = children_sizer
```

It is possible to define borders around the assigned sizer (relative to the edges of the primitive). These borders will affect the initial, "native" size of the primitive; if the width and/or height passed in for the `size` parameter are too small to accommodate those borders, they will automatically be enlarged to make them fit:

```python
# the requested size cannot encompass the given sizer borders, so the
# height will be set to 12 instead of 8
parent_prim = Primitive(size=(25, 8), sizer_borders=(8, 8, 6, 6))
```

A cell can be removed from a sizer, with the option to destroy it and whatever object it holds:

```python
sizer_cell = prim.sizer_cell
sizer.remove_cell(sizer_cell, destroy=True)
```

If the cell is not destroyed, it can be re-added to the same sizer or to a different sizer afterwards:

```python
sizer_cell = prim.sizer_cell
sizer1.remove_cell(sizer_cell)
# insert the cell into another sizer, before its second cell
sizer2.add_cell(sizer_cell, index=1)
```


## Creating a grid-like layout

By default, objects will be added to one single row (in the case of a horizontal sizer) or column (for a vertical sizer), no matter how many are added.
It is possible to change this behavior by assigning a value bigger than zero to the `prim_limit` parameter of the Sizer constructor. Whenever an object would be added to the current row (or column) beyond the limit imposed by this value, that object will instead be added to a new row (or column). This will result in a grid-like layout, with rows as well as columns. In this context, the "grow direction" of the sizer is its "primary direction" (hence the name `prim_dir` of the first constructor parameter), while the other direction is then considered to be its "secondary direction".

```python
# objects will be added horizontally, with a maximum of 3 objects per row
sizer1 = Sizer("horizontal", prim_limit=3)

# objects will be added vertically, with a maximum of 4 objects per column
sizer2 = Sizer("vertical", prim_limit=4)
```

All cells that belong to the same row will have the same height, while all those in one and the same column will have the same width.
The minimum height of a row is the largest of the minimum heights of all of its cells. Similarly, the minimum width of a column is the largest of the minimum widths of all of its cells.


## Adding space between objects in a sizer

### Inserting gaps between rows and columns

To keep a specific, minimum distance between sizer cells, it is possible to define space between the rows and columns of that sizer.
These horizontal and vertical "gaps" can be set separately with the `gaps` parameter of the Sizer constructor:

```python
# create a sizer with 20-pixel gaps between columns and 10-pixel gaps between rows
sizer = Sizer("horizontal", prim_limit=3, gaps=(20, 10))
```

### Adding borders around objects

Borders can be defined for an object when it is added to a sizer. These are the left, right, bottom and top offsets from the corresponding sides of its cell.
A tuple consisting of the four corresponding integer values is passed in to the `add` method for the `borders` parameter:

```python
offset_left = 10
offset_right = 5
offset_bottom = 20
offset_top = 15
borders = (offset_left, offset_right, offset_bottom, offset_top)
sizer.add(prim, borders=borders)
```

The minimum size of a cell is the sum of the minimum size of the contained object and the borders around that object.


## Requesting space for cells using row or column proportions

The available space in a sizer depends on the minimum sizes of its rows and columns and the gaps between them. When there is more than strictly needed by a row or column, a choice needs to be made regarding the use of this space.

A proportion is used to decide how much of the available space (in a certain direction) will be taken up by a particular row or column (and transferred to all of its cells).

Default proportions can be set per sizer (local defaults), but also for all sizers (global defaults). The initial local default proportion for rows and columns is `-1.0`, meaning that the global default proportions (initially set to `0.0`) will be used instead.

```python
# set a default vertical proportion of 1.0 for all rows of all sizers but no
# new default horizontal proportion for any columns
Sizer.set_global_default_proportions(row_proportion=1.)
# create a new sizer...
sizer = Sizer("horizontal")
# ...and set its own default vertical proportion for all of its rows to 0.0
# to override the global default value, but leave the default horizontal
# value to -1.0, so the global default will be used for that instead
sizer.set_default_proportions(row_proportion=0.)
```

To request specific proportions for a particular object added to a sizer, pass in the desired values to the `Sizer.add` method. Both horizontal and vertical proportions need to be specified together for the `proportions` parameter:

```python
# add a primitive, requesting a horizontal proportion of 1.0 for its column but no
# individual vertical proportion for its row
sizer.add(prim, proportions=(1., -1.))
```

The requested proportions get associated with the cell of the added object. That means that when the cell is removed from its sizer and later added to a different row and/or column, those proportions will then affect that new row and/or column instead of the old one. This can preserve the way the object gets resized.

If no cells of a particular row or column have a non-zero proportion, this row or column will not make use of the excess space at all; it will simply keep its minimum size.

A proportion is only meaningful in the presence of other rows or columns with a proportion. If only one row or column has a non-zero proportion, it will take up ALL available space, no matter how small the given value actually is. When there are multiple rows or columns with non-zero proportions, the available space is divided between them, depending on the ratio of those proportions:

```python
sizer = Sizer("horizontal")
# request for column of prim1 to take up 1/3 of the available horizontal space
sizer.add(prim1, proportions=(1., 0.))
# request for column of prim2 to take up 2/3 of the available horizontal space
sizer.add(prim2, proportions=(2., 0.))
```

In the above example, `prim1`'s column gets one third of the available space, while `prim2`'s column gets two thirds.
The actual values don't matter that much; they could be 2.0 and 4.0 or 0.5 and 1.0 instead of 1.0 and 2.0 and the result would be the same.

Especially when working with a grid-like sizer, it is important to note that the proportion applied to a column will be the largest of all horizontal proportions associated with its cells. Similarly, the proportion applied to a row will be the largest of all vertical proportions associated with its cells.

Sometimes it may be convenient to have a row or column set to resize proportionately (overriding the defaults), without having to associate that proportion with any of its cells (e.g. when the index of that row or column is known in advance). To that end, an explicit proportion can be set for a row or column.
In that case, it overrides the corresponding proportions that have been associated with the cells of that row or column:

```python
# create a horizontal sizer with 2 columns
sizer = Sizer("horizontal", prim_limit=2)
# set an explicit horizontal proportion for the second column
sizer.set_column_proportion(index=1, proportion=1.)
# add prim1 to the first column, requesting a horizontal proportion of 1.5
sizer.add(prim1, proportions=(1.5, 0.))
# add prim2 to the second column, requesting a horizontal proportion of 3.0;
# this will have no effect, since an explicit proportion of 1.0 has been set
# for the second column
sizer.add(prim2, proportions=(3., 0.))
# add prim3 to the first column, requesting a horizontal proportion of 2.0;
# the proportion to be used for the first column is now set to 2.0, since this
# is a bigger value than the proportion of 1.5 which was previously requested
sizer.add(prim3, proportions=(2., 0.))
# add prim4 to the second column, without requesting a horizontal proportion;
# the cell that contains prim4 will nevertheless still take up all of the width
# assigned to the second column, just like prim2's cell
sizer.add(prim4)
# add prim5 to the first column, requesting a horizontal proportion of 0.5;
# this will not work, because this is a smaller value than the proportion of 2.0
# which was previously requested
sizer.add(prim5, proportions=(.5, 0.))
```

It is also possible to clear an explicitly set proportion, in which case the largest of the corresponding proportions associated with the cells of the row or column is used instead (or the defaults, if no cells have proportions associated with them):

```python
# clear the explicit horizontal proportion that was set for the third column
sizer.clear_column_proportion(index=2)
# clear the explicit vertical proportions that were set for any rows
sizer.clear_row_proportions()
```

```python
# clear the explicit proportions that were set for any rows or columns
sizer.clear_proportions()
```

### The effect of borders on proportions

Although borders are never scaled, they are considered to be an integral part of the cell, which is important to keep in mind when setting proportions. Consider the following example:

```python
sizer = Sizer("horizontal")
sizer.add(prim1, proportions=(1., 0.))
sizer.add(prim2, proportions=(1., 0.), borders=(20, 20, 0, 0))
sizer.add(prim3, proportions=(1., 0.))
```

The code above will produce a layout in which the middle primitive looks smaller than the other two, due to the borders not being taken into account when distributing the available width to their columns.
If this is a problem, it might be preferable to insert size tuples in between the primitives, even though these additional objects will make computing the layout less efficient. But in case these borders are all equal and should appear between all primitives, [inserting gaps](https://github.com/Epihaius/General-purpose-Layout-System/wiki#inserting-gaps-between-rows-and-columns) between the columns would be an even better solution.


## Aligning an object within its cell

If the size of a cell is bigger than its minimum size, the object within can occupy the cell space in several ways. It can be set to expand itself to take up the entire width and/or height of the cell, it can be centered horizontally and/or vertically within the cell, or it can be left-, right-, bottom- or top-aligned.
So the available values (for each direction) for the `alignments` parameter are:
* `"expand"` (the default for both directions)
* `"min"` (left-aligned in horizontal direction, top-aligned in vertical direction)
* `"max"` (right-aligned in horizontal direction, bottom-aligned in vertical direction)
* `"center"`

Just like proportions, both horizontal and vertical alignments need to be specified together:

```python
sizer = Sizer("horizontal")
# request for prim1 to be left-aligned while taking up all available
# vertical space within its cell
sizer.add(prim1, alignments=("min", "expand"))
# request for prim2 to be centered horizontally while being bottom-aligned
# within its cell
sizer.add(prim2, alignments=("center", "max"))
```


## Distribution of available space - quick recap

Assigning space to objects in a sizer occurs in several steps.
* In the first step, a certain width and height get assigned to the sizer itself.
* In a second step, the width is assigned proportionately to the columns of the sizer, while the height is assigned proportionately to its rows. Each cell (the "intersection" of a particular row and column) will have the width of its column and the height of its row. These proportions can be set directly for a specific row or column, or they can be associated with a specific cell. The former will override the latter. In case only the latter is done, a row or column will be given the largest of the proportions associated with its cells. If neither is done, default values will be applied.
* In a third and final step, an object within a cell can be assigned all of its cell's width and/or height by setting its horizontal and/or vertical alignment to `"expand"`. (The other alignment options leave the object at its minimum size and only affect its placement within its cell.)
