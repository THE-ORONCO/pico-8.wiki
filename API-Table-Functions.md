# Table Functions

With the exception of PAIRS(), the following functions and the # operator apply only to tables that are indexed starting from 1 and do not have NIL entries. All other forms of tables can  be considered as hash maps or sets, rather than arrays that have a length.

## ADD(TBL, VAL, [INDEX])

Add value VAL to the end of table TBL. Equivalent to:

```lua
TBL[#TBL + 1] = VAL
```

If index is given then the element is inserted at that position:

```lua
FOO={}        -- CREATE EMPTY TABLE
ADD(FOO, 11)
ADD(FOO, 22)
PRINT(FOO[2]) -- 22
```

## DEL(TBL, VAL)

Delete the first instance of value VAL in table TBL. The remaining entries are shifted left one index to avoid holes.

Note that VAL is the value of the item to be deleted, not the index into the table. (To remove an item at a particular index, use DELI instead). DEL returns the deleted item, or returns no value when nothing was deleted.

```lua
A={1,10,2,11,3,12}
FOR ITEM IN ALL(A) DO
    IF (ITEM < 10) THEN DEL(A, ITEM) END
END
FOREACH(A, PRINT) -- 10,11,12
PRINT(A[3])       -- 12
```

## DELI(TBL, [I])

Like [DEL()](#deltbl-val), but remove the item from table TBL at index I When I is not given, the last element of the table is removed and returned.

## COUNT(TBL, [VAL])

Returns the length of table t (same as #TBL) When VAL is given, returns the number of instances of VAL in that table.

## ALL(TBL)

Used in FOR loops to iterate over all items in a table (that have a 1-based integer index), in the order they were added.

```lua
T = {11,12,13}
ADD(T,14)
ADD(T,"HI")
FOR V IN ALL(T) DO PRINT(V) END -- 11 12 13 14 HI
PRINT(#T) -- 5
```

## FOREACH(TBL, FUNC)

For each item in table TBL, call function FUNC with the item as a single parameter.

```lua
FOREACH({1,2,3}, PRINT)
```

## PAIRS(TBL)

Used in FOR loops to iterate over table TBL, providing both the key and value for each item. Unlike [ALL()](#alltbl), [PAIRS()](#pairstbl) iterates over every item regardless of indexing scheme. Order is not guaranteed.

```lua
T = {["HELLO"]=3, [10]="BLAH"}
T.BLUE = 5;
FOR K,V IN PAIRS(T) DO
    PRINT("K: "..K.."  V:"..V)
END
```

Output:

```text
K: 10  v:BLAH
K: HELLO  v:3
K: BLUE  v:5
```
