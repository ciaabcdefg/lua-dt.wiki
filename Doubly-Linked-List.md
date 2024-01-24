# Doubly Linked List - `list.lua`

A **doubly linked list** is a data structure consisting of data holders known as **nodes**. A **node** contains the data, the references to the previous and next nodes in the list. While accessing data on the list is slow, it allows data of multiple types, be it a number, a string, a table; anything. The doubly linked list is similar to the regular singly linked list, except the latter can only be traversed in only direction.

## Initialization
### `List.new(fromTable: table [optional]): list`
**Time complexity:** $O(n)$ for $n$ elements in `fromTable`
* Initializes a new list. If `fromTable` is empty, this creates an empty list. 
* Otherwise, the list is initialized according to `fromTable`.

### Examples
This creates an empty list.
```lua
local list = require("datatypes.list")
local myList = list.List.new()

print(myList)
```
**Output**: `[]`

On the other hand, this creates an initialized list from a table.
```lua
local list = require("datatypes.list")
local myList = list.List.new({1, 2, 3, "FooBar", 5})

print(myList)
```
**Output**: `[1, 2, 3, FooBar, 5]`

---

## Attributes

| Name | Type | Description |
| --- | --- | --- |
| `list.size` | `number` | An integer denoting the size of the list. |
| `list.front` | `Node` | The node at the front of the list. For empty lists, this is `nil` by default. |
| `list.back` | `Node` | The node at the back of the list. Like `list.front`, this is `nil` for empty arrays. |
---

## Methods
### `list.pushBack(value: any): void`
**Time complexity:** $\Theta(1)$
* Inserts a new element `value` at the back of the list.

### Example
```lua
local list = require("datatypes.list")
local myList = list.List.new()

print(myList)
myList.pushBack(2)
print(myList)

myList.pushBack("Hello")
print(myList)
```
**Output**: 
```
[]
[2]
[2, Hello]
```
