# Document models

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