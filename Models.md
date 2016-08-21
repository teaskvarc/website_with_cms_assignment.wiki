# Document models

* s tem definiramo tip podatka, tip dokumenta, ki ga želimo shraniti
* temu rečemo Mongodb collection (primer: article collection)
* samo stvari, ki jih tukaj definiramo, lahko potem shranimo v bazo

### Article (na takšen način lahko spišemo načrt našega objekta)

```javascript
{
   title         : String,
   body          : String,
   imageUrls     : [String],
   author        : String,
   dateCreated   : { type:Date, default: Date.now },
   tags          : [String]
}
```

### Project

```javascript
{
   title         : String,
   body          : String,
   imageUrls     : [String],
   link          : String,
   status        : { type: Boolean, default: false },
   author        : String,
   dateCreated   : { type:Date, default: Date.now },
   tags          : [String]
}

```







