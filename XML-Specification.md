Example XML Document
--------------------

```XML
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<TextureAtlas imagePath="atlas.png">
  <SubTexture name="Player_Back1" x="0" y="0" width="22" height="30" />
  <SubTexture name="Player_Back2" x="22" y="0" width="22" height="29" />
  <SubTexture name="Player_Back3" x="44" y="0" width="22" height="29" />
  <SubTexture name="Player_Front1" x="66" y="0" width="22" height="30" />
  <SubTexture name="Player_Front2" x="88" y="0" width="22" height="29" />
  <SubTexture name="Player_Front3" x="110" y="0" width="22" height="29" />
  <SubTexture name="Player_Left1" x="132" y="0" width="16" height="31" />
  <SubTexture name="Player_Left2" x="148" y="0" width="17" height="31" />
  <SubTexture name="Player_Left3" x="165" y="0" width="16" height="31" />
  <SubTexture name="Player_Right1" x="181" y="0" width="16" height="31" />
  <SubTexture name="Player_Right2" x="197" y="0" width="17" height="31" />
  <SubTexture name="Player_Right3" x="214" y="0" width="16" height="31" />
</TextureAtlas>
```

Explanation of Attributes
-------------------------

### TextureAtlas

_Snippet_
```xml
<TextureAtlas imagePath="atlas.png">
```

| Attribute |            Purpose            |
|:----------|:------------------------------|
| imagePath | Relative path to sprite atlas |

### SubTexture

_Snippet_
```xml
<SubTexture name="Player_Back1" x="0" y="0" width="22" height="30" />
```

| Attribute |            Purpose            |
|:----------|:------------------------------|
| name      | Filename of subsprite         |
| x         | Horizontal position of origin |
| y         | Vertical position of origin   |
| width     | Pixel width of subsprite      |
| height    | Pixel height of subsprite     |

Note that the origin is the absolute top-left of the subsprite.