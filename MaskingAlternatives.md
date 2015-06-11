## Masking Morph Model Alternatives

*Masking* is another morphing strategy used to reduce a morph model's set of alternatives, from which the winner alternative is chosen.

#### Promoting vs. Masking

Before presenting the masking strategy, we need to get more information on how the promoting strategy works.

##### Promoting

Let us consider the following simple morph model 

```
(Offline or Online) with (Raw or Pretty)
```

This model can be depicted as a tree shown on the following figure.

![Default promotion tree](https://raw.githubusercontent.com/zslajchrt/morpheus/master/src/main/doc/pict/deafultPromotionTree.png)

The model has two dimensions that correspond to the two disjunctors (``or``) in the model.

According to the rules described [here](MorphingStrategies) the list of the alternatives will be sorted this way:

`contactCoord=0, printerCoord=0`

1. **`{0, 2}`**
2. `{1, 2}`
3. `{0, 3}`
4. `{1, 3}` 

`contactCoord=1, printerCoord=0`

![Promotion tree 1](https://raw.githubusercontent.com/zslajchrt/morpheus/master/src/main/doc/pict/promotionTree1.png)
 
`contactCoord=1, printerCoord=1`

![Promotion tree 2](https://raw.githubusercontent.com/zslajchrt/morpheus/master/src/main/doc/pict/promotionTree2.png)

`contactCoord=0, printerCoord=1`

![Promotion tree 3](https://raw.githubusercontent.com/zslajchrt/morpheus/master/src/main/doc/pict/promotionTree3.png)

##### Masking

`{fragments}[OfflineBit, OnlineBit, RawBit, PrettyBit]`

1. `{0, 2}[0, 0, 0, 0]`
2. `{1, 2}[0, 0, 0, 0]`
3. `{0, 3}[0, 0, 0, 0]`
4. `{1, 3}[0, 0, 0, 0]` 

sdasdasdas

1. `{0, 2}[0, 0, 0, 0]`
2. `{1, 2}[0, 0, 0, 0]`
3. `{0, 3}[0, 0, 0, 1]`
4. `{1, 3}[0, 0, 0, 1]` 

sadasdasasdasdasdas

1. **`{0, 3}[0, 0, 0, 1]`**
2. `{1, 3}[0, 0, 0, 1]` 

sasdasdsa

1. `{0, 2}[0, 0, 0, 0]`
2. `{1, 2}[0, 1, 0, 0]`
3. `{0, 3}[0, 0, 0, 1]`
4. `{1, 3}[0, 1, 0, 1]` 

ddddd

1. **`{1, 3}[0, 1, 0, 1]`**