# Logbook

## 2022-10-03
I have started to implement a BST order repository. Here is the [mikado](https://miro.com/app/board/uXjVPSu3um4=/?moveToWidget=3458764534966432457&cot=14)

I'll have to check the persistence in a price subset (i.e: for each same price, a set of orders exists)

## 2022-09-29
Before moving to Level 2, refactoring the existing repository using AVL tree might be a good option:
- ease the search of possible prices
- node keys are prices with a set of buy/sell orders
- buy orders tree in descending order
- sell orders tree in ascending orders
- have to check if we create a tree with 2 "sides": left side for buy orders, right side for sale orders:
    ```mermaid
        graph TD;
            buy_price1[2.00]
            buy_price2[1.80]
            buy_price3[1.50]
            buy_price4[1.20]
            sell_price1[1.20]
            sell_price2[1.50]
            sell_price3[1.80]
            sell_price4[2.00]
            Orders --> buy;
            Orders --> sell;
            buy --> buy_price1
            buy_price1 --> buy_price2
            buy_price2 --> buy_price3
            buy_price3 --> buy_price4
            sell --> sell_price1
            sell_price1 --> sell_price2
            sell_price2 --> sell_price3
            sell_price3 --> sell_price4
            
     ```
  But I am not sure how the tree will behave, maybe I'll need two trees (one for each type of order)
- have to think about the index (id) as the search might take long

## 2022-09-27
**Floating point precision :**
Easing representation and manipulation of floating numbers can be done using [Fixed point arithmetic](https://en.wikipedia.org/wiki/Fixed-point_arithmetic) (here is an [introduction](http://www.cpplab.net/web/dsp/fp.pdf)).

The basic idea is:
- store an integer and the fractional part => 
  
  ```json
   {
     "value": 1375000000, 
     "float_point_position": 2, 
     "multiplier": 100000000
  }
   ```
  the result gives `1375000000/100000000 = 13.75` move to `float_point_position 1.375`
  
  Maybe this type is more accurate (where fixed point is the fractional part and as we know what kind of object we are dealing with, we just multiply / divide with the fixed point) => 
  ```json
  {
    "value": 1375, 
    "fixed_point": 1000
  } 
  ``` 
  gives 1.375 if bitcoins or 1.375 if euros 
  ```json
  {
    "value": 1375, 
    "fixed_point": 100
  } 
  ```
  gives 13.75 if bitcoins or 13.75 if euros
