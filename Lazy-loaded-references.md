# Morphium's Lazy Loading of references
morphium supports lazy loading of references. This is easy to use, just add `@Reference(lazyLoading=true)` to the reference you want to have lazy loaded.
```java
@Entity
public class MyEntity {
   ....
   @Reference(lazyLoading=true)
   private UncachedObject myReference;  //will be loaded when first accessed
   @Reference
   private MyEntity ent; //will be loaded when this object is loaded - use with caution
                         //this could cause an endless loop
   private MyEntity embedded; //this object is not available on its on
                              //its embedded as subobject in this one
}
```



# how does it work
When a reference is being lazy loaded, the corresponding field will be set with an Proxy for an instance of the correct type, where only the ObjectID is set. Any access to it will be catches by the proxy, and any method will cause the object to be read from DB and unmarshalled. Hence this object will only be loaded upon first access..
