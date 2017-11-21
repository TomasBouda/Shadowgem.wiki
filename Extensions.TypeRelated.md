## <a name="l1"></a> :red_circle: *Type* Extensions.TypeRelated.PropertyTree

Class for storing property tree that is constructed by [CreatePropertyTree](#l2)
 for given [Type](#l3)


***
### <a name="l4"></a> :small_orange_diamond: *Property* Extensions.TypeRelated.PropertyTree.Name

Name of property


***
### <a name="l3"></a> :small_orange_diamond: *Property* Extensions.TypeRelated.PropertyTree.Type

Property type


***
### <a name="l5"></a> :small_orange_diamond: *Property* Extensions.TypeRelated.PropertyTree.IsEnum

Gets


***
### <a name="l6"></a> :small_orange_diamond: *Property* Extensions.TypeRelated.PropertyTree.Value

Property Value


***
### <a name="l7"></a> :small_orange_diamond: *Property* Extensions.TypeRelated.PropertyTree.ChildProperties

Child properties if property is not simple type [IsSimple](#l8)


***
### <a name="l9"></a> :small_blue_diamond: *Method* Extensions.TypeRelated.PropertyTree.#ctor(System.String,System.Type,System.Object,System.Collections.Generic.List{Extensions.TypeRelated.PropertyTree})

Constructs [PropertyTree](#l1)



Param | Description
--- | ---
name |
type |
value |
childProperties |

***
## <a name="l10"></a> :red_circle: *Type* Extensions.TypeRelated.TypeExtensions
[Type](https://www.google.cz/search?q=System.Type)
 related extension methods


***
### <a name="l8"></a> :small_blue_diamond: *Method* Extensions.TypeRelated.TypeExtensions.IsSimple(System.Type)

Returns `true` if given [Type](https://www.google.cz/search?q=System.Type)
 is primitive or Enum or [String](https://www.google.cz/search?q=System.String)
 or [Decimal](https://www.google.cz/search?q=System.Decimal)
 or [DateTime](https://www.google.cz/search?q=System.DateTime)



Param | Description
--- | ---
type |

**Returns:**

***
### <a name="l2"></a> :small_blue_diamond: *Method* Extensions.TypeRelated.TypeExtensions.CreatePropertyTree(System.Type,System.Object,System.Type[])

Creates property tree from given [Type](https://www.google.cz/search?q=System.Type)



Param | Description
--- | ---
type |
refObject |
ignoredTypes |

**Returns:**

***