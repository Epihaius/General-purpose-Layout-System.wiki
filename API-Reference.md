## class `Sizer`

### `__init__`(prim_dir: _str_, prim_limit: _int_, gaps: _int tuple_)
Create a sizer whose objects will be added in the direction specified by `prim_dir`. Its value can be either `"horizontal"` or `"vertical"`.  
If `prim_limit` is bigger than zero, after adding that number of objects, the next object will be added to a new row (if `prim_dir` equals `"horizontal"`) or column.  
The amount (in arbitrary units) of horizontal and/or vertical space to be added between the columns and/or rows of this sizer is controlled with the `gaps` parameter. Default is `(0, 0)`.
<br/><br/>

### `destroy`()
This method will destroy all of the cells and their objects as well.  
It is usually not necessary to call this method directly; it gets called automatically when removing this sizer's cell from the containing sizer using [`Sizer.remove_cell(cell, destroy=True)`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#remove_cellcell-sizercell-destroy-bool).
<br/><br/>

### `clear`(destroy_cells: _bool_)
Remove all cells from this sizer, optionally destroying them as well as the objects they contain.
<br/><br/>

### `add`(obj: [_Primitive_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive)|[_Sizer_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer)|_int tuple_, proportions: _float tuple_, alignments: _str tuple_, borders: _int tuple_, index: _int_) → [SizerCell](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell)
Append (if `index` is `None`) or insert either a [`Primitive`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive) or [`Sizer`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer) instance or a `(width, height)` tuple (empty space).  
A [`SizerCell`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell) will be created to "contain" the given object. This cell will have the width of its column and the height of its row. To make that column and/or row take up a certain amount of the space available to this sizer, a horizontal and/or vertical proportion can be requested which will be associated with the cell. What proportions will ultimately be used for the column/row depends on those associated with other cells and those set explicitly for that column/row. The default value for `proportions` is `(-1.0, -1.0)`, meaning that the local or global defaults will be considered instead.  
With the `alignments` parameter, the given object can be set to expand so it takes up all of its cell's width and/or height, or it can be aligned to the cell in several ways. The possible values (for both the horizontal and the vertical direction) are:
* `"expand"` (the default)
* `"min"` (left-aligned for horizontal sizers, top-aligned for vertical sizers)
* `"max"` (right-aligned for horizontal sizers, bottom-aligned for vertical sizers)
* `"center"`

The given object can also be given different `borders`; these are the offsets (in arbitrary units) from the left, right, bottom and top sides of its cell.
<br/><br/>

### `add_cell`(cell: [_SizerCell_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell), index: _int_)
Append (if `index` is `None`) or insert a cell that does not currently belong to any sizer.
<br/><br/>

### `remove_cell`(cell: [_SizerCell_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell), destroy: _bool_)
Remove the given cell from this sizer, optionally destroying it and the object it contains.
<br/><br/>

### `get_primitives`(include_attached: _bool_) → list
Return a list of all the [`Primitive`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive) instances (and their "descendant" primitives if `include_attached` is `True`) whose layout is controlled by this sizer.
<br/><br/>

### `set_min_size_stale`(stale: _bool_)
This method can be called to force or prevent a recalculation of the minimum size of this sizer when [`update_min_size`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#update_min_size---int-tuple) is called.  
Use with caution.
<br/><br/>

### `update_min_size`() → int tuple
Recalculate the minimum size of this sizer.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### _static_ `get_global_default_proportions`() → float tuple
Return the proportions to be applied to *any* sizer's columns and rows when there is no explicitly set proportion and no proportions associated with any cells for those columns and/or rows.
<br/><br/>

### _static_ `set_global_default_proportions`(column_proportion: _float_, row_proportion: _float_)
Set the proportions to be applied to *any* sizer's columns and rows when there is no explicitly set proportion and no proportions associated with any cells for those columns and/or rows. The default value for both parameters is `0.0`.
<br/><br/>

### `get_default_proportions`() → float tuple
Return the proportions to be applied to *this* sizer's columns and rows when there is no explicitly set proportion and no proportions associated with any cells for those columns and/or rows.
<br/><br/>

### `set_default_proportions`(column_proportion: _float_, row_proportion: _float_)
Set the proportions to be applied to *this* sizer's columns and rows when there is no explicitly set proportion and no proportions associated with any cells for those columns and/or rows. The default value for both parameters is `-1.0`, meaning that the global defaults will be used instead.
<br/><br/>

### `has_row_proportion`(index: _int_) → bool
Check whether a vertical proportion has been explicitly set for the row with the given index.
<br/><br/>

### `get_row_proportion`(index: _int_) → float
Return the vertical proportion that has been explicitly set for the row with the given index.  
It is an error to call this if [`has_row_proportion(index)`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#has_row_proportionindex-int---bool) returns False.
<br/><br/>

### `set_row_proportion`(index: _int_, proportion: _float_)
Explicitly set a vertical proportion for the row with the given index. It will override the vertical proportions associated with any cell added to that row.
<br/><br/>

### `clear_row_proportion`(index: _int_)
Remove the vertical proportion that has been explicitly set for the row with the given index.  
This undoes the effect of a previous call to [`set_row_proportion`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#set_row_proportionindex-int-proportion-float) for that row; its new vertical proportion will be the largest one of those associated with its cells (or the local or global default value if there are no proportions associated with any cells).
<br/><br/>

### `clear_row_proportions`()
Remove the vertical proportions that were explicitly set for any of the rows of this sizer.  
See [`clear_row_proportion`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#clear_row_proportionindex-int).
<br/><br/>

### `has_column_proportion`(index: _int_) → bool
Check whether a horizontal proportion has been explicitly set for the column with the given index.
<br/><br/>

### `get_column_proportion`(index: _int_) → float
Return the horizontal proportion that has been explicitly set for the column with the given index.  
It is an error to call this if [`has_column_proportion(index)`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#has_column_proportionindex-int---bool) returns False.
<br/><br/>

### `set_column_proportion`(index: _int_, proportion: _float_)
Explicitly set a horizontal proportion for the column with the given index. It will override the horizontal proportions associated with any cell added to that column.
<br/><br/>

### `clear_column_proportion`(index: _int_)
Remove the horizontal proportion that has been explicitly set for the column with the given index.  
This undoes the effect of a previous call to [`set_column_proportion`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#set_column_proportionindex-int-proportion-float) for that column; its new horizontal proportion will be the largest one of those associated with its cells (or the local or global default value if there are no proportions associated with any cells).
<br/><br/>

### `clear_column_proportions`()
Remove the horizontal proportions that were explicitly set for any of the columns of this sizer.  
See [`clear_column_proportion`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#clear_column_proportionindex-int).
<br/><br/>

### `clear_proportions`()
Remove the proportions that were explicitly set for any of the rows and columns of this sizer.  
See [`clear_row_proportion`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#clear_row_proportionindex-int) and [`clear_column_proportion`](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#clear_column_proportionindex-int).
<br/><br/>

### `get_size`() → int tuple
Return the width and height of this sizer.
<br/><br/>

### `set_size`(size: _int tuple_, force: _bool_)
Set the width and height of this sizer and all of the objects controlled by it.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### `get_pos`(net: _bool_) → int tuple
Return the current coordinates of this sizer. The position is relative to the layout origin if `net` is `True`, otherwise it is relative to the outermost containing sizer's origin (if this is a sub-sizer).
<br/><br/>

### `set_pos`(pos: _int tuple_)
Set the new coordinates of this sizer.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### `update_positions`()
Update the coordinates of this sizer and all of the objects controlled by it.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### `update`(size: _int tuple_)
Update the minimum size, the actual size and the coordinates of this sizer and all of the objects controlled by it.  
This method should usually be called on the "main" sizer, whenever the available size is changed.
<br/><br/>

### **Public attributes**
**`type` → str:** `"sizer"`.  
**`prim_dir` → str:** the primary direction in which objects are added to this sizer.  
**`prim_limit` → int:** the maximum number of objects that can be added along the primary direction of this sizer.  
**`gaps` → int tuple:** the horizontal and vertical space between the columns and rows of this sizer.  
**`owner` → [Sizer](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer)|[Primitive](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive):** the object that this sizer belongs to (either it's a sub-sizer or it's assigned to a primitive).  
**`owner_primitive` → [Primitive](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive):** the primitive that this sizer ultimately belongs to (directly assigned to or as a sub-sizer).  
**`sizer_cell` → [SizerCell](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell):** the cell that this sizer is contained in (if it's a sub-sizer).  
**`default_size` →  int tuple:** the minimum size of this sizer without any cells.  
**`min_size` →  int tuple:** the minimum size of this sizer needed to accommodate all of its cells.  
**`cells` → list:** the cells in this sizer.
<br/><br/>

## class `SizerCell`

### `__init__`(sizer: [_Sizer_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer), obj: [_Primitive_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive)|[_Sizer_](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer)|_int tuple_, obj_type: _str_, proportions: _float tuple_, alignments: _str tuple_, borders: _int tuple_)
Create a cell to contain the given object `obj`.  
`SizerCell` instances should never be created by application code, as they are automatically created when adding objects to a sizer.
<br/><br/>

### `destroy`()
Destroy this cell and the object it contains.
<br/><br/>

### `update_min_size`() → int tuple
Recalculate the minimum size of this cell.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### `get_size`() → int tuple
Return the width and height of this cell.
<br/><br/>

### `set_size`(size: _int tuple_)
Set the width and height of this cell.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### **Public attributes**
**`type` → str:** the type of the object in this cell (`"primitive"`, `"sizer"` or `"size"`).  
**`object` → [Primitive](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-primitive)|[Sizer](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer)|int tuple:** the object in this cell.  
**`sizer` → [Sizer](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer):** the sizer that this cell belongs to.  
**`proportions` → float tuple:** the proportions associated with this cell.  
**`alignments` → str tuple:** the sides of this cell that its object is aligned to.  
**`borders` → int tuple:** the offsets of this cell's object from the sides of the cell.  
**`object_offset` →  int tuple:** the left and top offsets of this cell's object.  
**`min_size` →  int tuple:** the minimum size of this cell needed to accommodate its object and the borders around it.
<br/><br/>

## class `Primitive`

### `__init__`(size: _int tuple_, sizer_borders: _int tuple_)
Create a primitive with a certain width and height to connect to the layout system.  
The given `sizer_borders` define the offsets of the sizer assigned to this primitive from the left, right, bottom and top sides of the primitive.
<br/><br/>

### `destroy`()
Destroy this primitive.  
It is usually not necessary to call this method directly; it gets called automatically when destroying the sizer cell it is contained in.
<br/><br/>

### `get_size`() → int tuple
Return the width and height of this primitive.
<br/><br/>

### `set_size`(size: _int tuple_) → int tuple
Set the width and height of this primitive.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### `get_pos`(net: _bool_) → int tuple
Return the current coordinates of this primitive. The position is relative to the layout origin if `net` is `True`, otherwise it is relative to the outermost containing sizer's origin (the former needs to be implemented in derived classes).
<br/><br/>

### `set_pos`(pos: _int tuple_)
Set the new coordinates of this primitive.  
This method should usually not be called by application code, as this is the task of the containing sizer.
<br/><br/>

### **Public attributes**
**`type` → str:** `"primitive"`.  
**`sizer` → [Sizer](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizer):** the sizer assigned to this primitive.  
**`sizer_cell` → [SizerCell](https://github.com/Epihaius/General-purpose-Layout-System/wiki/API-Reference#class-sizercell):** the sizer cell that this primitive is contained in.  
**`min_size` →  int tuple:** the minimum size of this primitive.  
**`on_destroy`, `on_resize`, `on_reposition`:** optional handlers to be called when `destroy`, `set_size` or `set_pos` is called, respectively.
<br/><br/>
