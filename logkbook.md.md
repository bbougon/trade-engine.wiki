# Logbook

## 2022-09-29
Before moving to Level 2, refactoring the existing repository using AVL tree might be a good option:
- ease the search of possible prices
- node keys are prices with a set of buy/sell orders
- buy orders tree in ascending order
- sell orders tree in descending orders
- have to check if we create a tree with 2 "sides": left side for buy orders, right side for sell orders

## 2022-09-27
**Floating point precision :**
Easing representation and manipulation of floating numbers can be done using [Fixed point arithmetic](https://en.wikipedia.org/wiki/Fixed-point_arithmetic) (here is an [introduction](http://www.cpplab.net/web/dsp/fp.pdf)).

The basic idea is:
- store an integer and the fractionnal part => {value: Integer, float_point_position: Integer, multiplier: Integer}, i.e {value: 1375000000, float_point_position: 2, multiplier: 100000000} gives 1375000000/100000000 = 13.75 move to float_point_position 1.375  (maybe this type is more accurate => {value: Integer, fixed_point: Integer} where fixed point is the fractionnal part and as we know what kind of object we are dealing with, we just multiply / divide with the fixed point, i.e {value: 1375, fixed_point: 1000} gives 1.375 bitcoins, {value: 1375, fixed_point: 100} gives 13.75 bitcoins).
