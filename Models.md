# Document models

### Article (na taksen nacin lahko spismo nacrt nasega objekta)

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