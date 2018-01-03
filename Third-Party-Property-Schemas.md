# Creating Third Party Property Schemas

In order to create a PropertySchema you need to implement the `PropertySchema` interface.  
Which consists:  
```java
public interface PropertySchema {
    String getKey();
    Map<String, Object> toProperties(Map<String, Object> source);
    Map<String, Object> toFields(Map<String, Object> properties);
    Set<String> toFields(Set<String> propertyKeys);
    Set<Object> getValues(PredicatesHolder predicatesHolder);
    default PredicatesHolder toPredicates(PredicatesHolder predicatesHolder){
        Stream<HasContainer> hasContainers = predicatesHolder.findKey(getKey());

        Set<PredicatesHolder> predicateHolders = hasContainers.map(this::toPredicate).collect(Collectors.toSet());
        return PredicatesHolderFactory.create(predicatesHolder.getClause(), predicateHolders);
    }
    default PredicatesHolder toPredicate(HasContainer hasContainer) { return null; }

    default Set<String> excludeDynamicFields() { return Collections.emptySet(); }
    default Set<String> excludeDynamicProperties() { return Collections.singleton(getKey()); }

    interface PropertySchemaBuilder {
        PropertySchema build(String key, Object conf, AbstractPropertyContainer container);
    }
}
```  

1. `getKey()` - Returns the property key.
2. `toProperties(Map<String, Object> source)` - Converts source fields to properties.
3. `toFields(Map<String, Object> properties)` - Converts properties to source data.
4. `toFields(Set<String> propertyKeys)` - Converts keys to source data field names.
5. `getValues(PredicatesHolder predicatesHolder)` - Returns possible values from PredicatesHolder.
6. `toPredicates(PredicatesHolder predicatesHolder)` - Converts the predicate to fit the source data.
7. `toPredicate(HasContainer hasContainer)` - Converts the predicate to fit the source data.
8. `excludeDynamicFields()` - Returns a set of keys to exclude from dynamic fields.
9. `excludeDynamicProperties()` - Returns a set of keys to exclude from dynamic properties.
10. `PropertySchemaBuilder` - An interface which represents a builder.

A simple example would be [FieldPropertySchema](https://github.com/unipop-graph/unipop/blob/master/unipop-core/src/org/unipop/schema/property/FieldPropertySchema.java).  
  
### Loading Third party Property Schemas
In order to load your property schemas all you need to do is add `propertySchemas` property in your configuration as a  
string array containing your builder classes canonical names.