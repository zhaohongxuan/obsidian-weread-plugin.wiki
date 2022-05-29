
把dataview变成card：参考文档 https://minimal.guide/Block+types/Cards

![](https://cdn.jsdelivr.net/gh/zhaohongxuan/picgo@master/20220529135016.png)

Front matter

```yaml
---
cssClasses: cards,cards-cols-5,iframe-wide,cards-cover,cards-align-bottom
---
```


Dataview:

```dataview
table without id("![]("+ cover + ")") as Cover, file.link as Name , author as Author, category, readYear as Year
from #阅读状态/阅读中  where cover != null and readYear=2022 
```
元数据增加相应的字段：

<img width="982" alt="image" src="https://user-images.githubusercontent.com/8613196/170854316-2179f931-23c7-433c-99df-88396fac8eac.png">
