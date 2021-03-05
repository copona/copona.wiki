* To delete something from some sheets, delete "row" but not row values.
Otherwise you will get error "Missing product_ids in worksheet X", like:

```
Export/Import: Missing product_ids in worksheet 'ProductOptionValues'!
No server data has been changed.
```

* There can be problems with values, like "1.000" -> to be formatted ar Text in excel import
* Strings, starting with "+", like "+1.0" and others will be forced to be formatted as string, 

```
if( (string)$val !== (string)(float)$val ) {
...
}
```