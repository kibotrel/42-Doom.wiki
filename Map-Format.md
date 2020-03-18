Level data is stored in simple text files (example [here]()) formatted in a way that is easy to parse and process but hard to read and understand on user side. By design, the file is read line by line so each object declaration must fit on a single line and informations come in a certain order to ensure the file integrity and coherence to build playable levels out of them.

In the following explanations, `"?"` represent where the numerical values should be set for parameter.

## Breakdown
### Header : 

This section contains critical informations about the file content (vertices and sectors amount). **This line must be at the top of the file** and formatted as : 

```
total vertexes ? sectors ?
```

| Parameter | Possible Values | Explanations
:---: | :---: | :---:
vertexes | `2 > ? > +INFINITY` | Strictly higher than 2 because you need at least 3 vertices to build a polygon
sectors | `0 > ? > +INFINITY` | Strictly higher than 0 because you need at least 1 sector to play around 