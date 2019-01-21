Each data structure has configurable attributes, and child elements (such as the cells of an array) may have configurable attributes of their own. To change the settings of an existing objects, its label must be used in the console. For
iterable objects such as arrays, ranges of child elements can be configured together.

Configure parent objects:
```
myarr123 fontFamily Purisa
```
![gif cant be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/conf1.gif)
Configure child elements:
```
myarr123[0] foreground #ff0
```
![gif cant be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/conf2.gif)
Configure a range of child elements:
```
myarr123[0:5] bg red
myarry123[5:] bg yellow
```
![gif cant be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/conf34.gif)
shorthand for configuring all children:
```
myarr123[] = 55      // set value to 55
```
![gif cant be loaded](https://github.com/danjeffries96/dsDraw/blob/master/docs/screenshots/conf5.gif)