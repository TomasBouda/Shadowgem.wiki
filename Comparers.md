## <a name="l106"></a> :red_circle: *Type* Comparers.InlineComparer`1

Allows you to compare inline with linq query



Type Param | Description
--- | ---
T |

***
### <a name="l107"></a> :small_blue_diamond: *Method* Comparers.InlineComparer`1.#ctor(System.Func{`0,`0,System.Boolean},System.Func{`0,System.Int32})

Creates instance of [`1](#l106)



Param | Description
--- | ---
equals | Pass lambda expression for comparison (t1, t2) => t1.Id == t2.Id



Param | Description
--- | ---
hashCode | Pass lambda expression for GetHashCode function. i => i.Id.GetHashCode()


***
### <a name="l108"></a> :small_blue_diamond: *Method* Comparers.InlineComparer`1.Equals(`0,`0)



Param | Description
--- | ---
x |
y |

**Returns:**

***
### <a name="l109"></a> :small_blue_diamond: *Method* Comparers.InlineComparer`1.GetHashCode(`0)



Param | Description
--- | ---
obj |

**Returns:**

***