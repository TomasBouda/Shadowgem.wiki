## <a name="l11"></a> :red_circle: *Type* Extensions.Char.CharExtensions
[Char](https://www.google.cz/search?q=System.Char)
 related extension methods


***
### <a name="l12"></a> :small_blue_diamond: *Method* Extensions.Char.CharExtensions.ToUpper(System.Char)

Shortcut for [ToUpper](https://www.google.cz/search?q=System.Char.ToUpper(System.Char))



Param | Description
--- | ---
ch |

**Returns:**

***
### <a name="l13"></a> :small_blue_diamond: *Method* Extensions.Char.CharExtensions.ToLower(System.Char)

Shortcut for [ToLower](https://www.google.cz/search?q=System.Char.ToLower(System.Char))



Param | Description
--- | ---
ch |

**Returns:**

***
## <a name="l14"></a> :red_circle: *Type* Extensions.Common.CommonExtensions

CommonExtensions


***
### <a name="l15"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.OneOf``1(System.Random,``0[])

Returns random element from given params collection



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
rnd |
things |

**Returns:**

***
### <a name="l16"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.Match(System.String,System.String)

Indicates whether the regular expression specified by `pattern`
finds a match in a specified input [String](https://www.google.cz/search?q=System.String)
.



Param | Description
--- | ---
value |
pattern |

**Returns:** `true` if there is a match

***
### <a name="l17"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.XmlSerialize``1(``0)
Serializes an object of type T in to an XML string


Type Param | Description
--- | ---
T | Any class type


Param | Description
--- | ---
obj | Object to serialize

**Returns:** A string that represents XML, empty otherwise

***
### <a name="l18"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.XmlDeserialize``1(System.String)
Deserializes an xml string into an object of Type T


Type Param | Description
--- | ---
T | Any class type


Param | Description
--- | ---
xml | XML as string to deserialize from

**Returns:** A new object of type T if successful, null if failed

***
### <a name="l19"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.GetDefaultValue``1(System.Nullable{``0})

Returns default value of given object



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
source |

**Returns:**

***
### <a name="l20"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.ToCurrency(System.Double,System.String)

Returns given [Decimal](https://www.google.cz/search?q=System.Decimal)
 value formated as currency



Param | Description
--- | ---
value |
cultureName |

**Returns:**

***
### <a name="l21"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.IsNullOrEmpty``1(``0)

Shortcut for [IsNullOrWhiteSpace](https://www.google.cz/search?q=System.String.IsNullOrWhiteSpace(System.String))



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
obj |

**Returns:**

***
### <a name="l22"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.DeepClone``1(``0)

Makes a copy from the object.
Doesn't copy the reference memory, only data.



Type Param | Description
--- | ---
T | Type of the return object.


Param | Description
--- | ---
item | Object to be copied.

**Returns:** Returns the copied object.

***
### <a name="l23"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.Clamp``1(``0,``0,``0)

Limit a value to a certain range. When the value is smaller/bigger than the range, snap it to the range border.



Type Param | Description
--- | ---
T | The type of the value to limit.


Param | Description
--- | ---
source | The source for this extension method.
start | The start of the interval, included in the interval.
end | The end of the interval, included in the interval.

***
### <a name="l24"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.IsNull(System.Object)
`object` == null



Param | Description
--- | ---
object |

**Returns:**

***
### <a name="l25"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.IsDirectory(System.String)

Returns `true` if given string is path to a directory



Param | Description
--- | ---
path |

**Returns:**

***
### <a name="l26"></a> :small_blue_diamond: *Method* Extensions.Common.CommonExtensions.IsFile(System.String)

Returns `true` if given string is path to a file



Param | Description
--- | ---
path |

**Returns:**

***
## <a name="l27"></a> :red_circle: *Type* Extensions.Data.DataTableExtensions
[DataTable](https://www.google.cz/search?q=System.Data.DataTable)
 related extension methods


***
## <a name="l28"></a> :red_circle: *Type* Extensions.DateAndTime.DateTimeExtensions
[DateTime](https://www.google.cz/search?q=System.DateTime)
 related extension methods
http://extensionoverflow.codeplex.com/SourceControl/latest#ExtensionMethods


***
### <a name="l29"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.Elapsed(System.DateTime)

Elapseds the time.



Param | Description
--- | ---
datetime | The datetime.

**Returns:** TimeSpan

***
### <a name="l30"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.WeekOfYear(System.DateTime,System.Globalization.CalendarWeekRule,System.DayOfWeek)

Weeks the of year.



Param | Description
--- | ---
datetime | The datetime.
weekrule | The weekrule.
firstDayOfWeek | The first day of week.

**Returns:**

***
### <a name="l31"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.WeekOfYear(System.DateTime,System.DayOfWeek)

Weeks the of year.



Param | Description
--- | ---
datetime | The datetime.
firstDayOfWeek | The first day of week.

**Returns:**

***
### <a name="l32"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.WeekOfYear(System.DateTime,System.Globalization.CalendarWeekRule)

Weeks the of year.



Param | Description
--- | ---
datetime | The datetime.
weekrule | The weekrule.

**Returns:**

***
### <a name="l33"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.WeekOfYear(System.DateTime)

Weeks the of year.



Param | Description
--- | ---
datetime | The datetime.
weekrule | The weekrule.

**Returns:**

***
### <a name="l34"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.GetDateTimeForDayOfWeek(System.DateTime,System.DayOfWeek,System.DayOfWeek)

Gets the date time for day of week.



Param | Description
--- | ---
datetime | The datetime.
day | The day.
firstDayOfWeek | The first day of week.

**Returns:**

***
### <a name="l35"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.FirstDateTimeOfWeek(System.DateTime)

Firsts the date time of week.



Param | Description
--- | ---
datetime | The datetime.

**Returns:**

***
### <a name="l36"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.FirstDateTimeOfWeek(System.DateTime,System.DayOfWeek)

Firsts the date time of week.



Param | Description
--- | ---
datetime | The datetime.
firstDayOfWeek | The first day of week.

**Returns:**

***
### <a name="l37"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.DaysFromFirstDayOfWeek(System.DayOfWeek,System.DayOfWeek)

Dayses from first day of week.



Param | Description
--- | ---
current | The current.
firstDayOfWeek | The first day of week.

**Returns:**

***
### <a name="l38"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.IsWeekend(System.DateTime)

Figure out if DateTime holds a date value that is a weekend



Param | Description
--- | ---
value |

**Returns:**

***
### <a name="l39"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.Readable(System.DateTime)

Returns given time as string formated to dd.MM.yyyy HH:mm:ss



Param | Description
--- | ---
dateTime |

**Returns:**

***
### <a name="l40"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.ReadableMs(System.DateTime)

Returns given time as string formated to dd.MM.yyyy HH:mm:ss:ms



Param | Description
--- | ---
dateTime |

**Returns:**

***
### <a name="l41"></a> :small_blue_diamond: *Method* Extensions.DateAndTime.DateTimeExtensions.UnixTimeStampToDateTime(System.Double)

Returns given unix timestamp as [DateTime](https://www.google.cz/search?q=System.DateTime)



Param | Description
--- | ---
unixTimeStamp |

**Returns:**

***
## <a name="l42"></a> :red_circle: *Type* Extensions.Enumeration.EnumExtensions

Enum related extension methods


***
### <a name="l43"></a> :small_blue_diamond: *Method* Extensions.Enumeration.EnumExtensions.GetDescription``2(``0,System.Type)

Returns [DescriptionAttribute](https://www.google.cz/search?q=System.ComponentModel.DescriptionAttribute)
 value for enum



Type Param | Description
--- | ---
T |
U |


Param | Description
--- | ---
enumerationValue |
attributeType |

**Returns:**

***
### <a name="l44"></a> :small_blue_diamond: *Method* Extensions.Enumeration.EnumExtensions.GetDescription``1(``0)

Returns [DescriptionAttribute](https://www.google.cz/search?q=System.ComponentModel.DescriptionAttribute)
 value for enum



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
enumerationValue |

**Returns:**

***
### <a name="l45"></a> :small_blue_diamond: *Method* Extensions.Enumeration.EnumExtensions.GetFlags(System.Enum)

https://stackoverflow.com/questions/5542816/printing-flags-enum-as-separate-flags



Param | Description
--- | ---
value |

**Returns:**

***
## <a name="l46"></a> :red_circle: *Type* Extensions.Linq.LinqExtensions
[Linq](https://www.google.cz/search?q=System.Linq)
 related extension methods

http://extensionoverflow.codeplex.com/SourceControl/latest#ExtensionMethods


***
### <a name="l47"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.ToCSVString(System.Linq.IOrderedQueryable)

Converts the Linq data to a comma separated string including header.



Param | Description
--- | ---
data | The data.

**Returns:**

***
### <a name="l48"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.ToCSVString(System.Linq.IOrderedQueryable,System.String)

Converts the Linq data to a comma separated string including header.



Param | Description
--- | ---
data | The data.
delimiter | The delimiter.

**Returns:**

***
### <a name="l49"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.ToCSVString(System.Linq.IOrderedQueryable,System.String,System.String)

Converts the Linq data to a comma separated string including header.



Param | Description
--- | ---
data | The data.
delimiter | The delimiter.
nullvalue | The null value.

**Returns:**

***
### <a name="l50"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.ForEach``1(System.Collections.Generic.IEnumerable{``0},System.Action{``0})

Shortcut for foreach statement



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
enum |
mapFunction |

***
### <a name="l51"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.OrderBy``1(System.Collections.Generic.IEnumerable{``0},System.String)

Orders Enumerable using given sort expression
Example: users.OrderBy("Name desc")



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
list |
sortExpression | Property and sort direction

**Returns:**

***
### <a name="l52"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.Randomize``1(System.Collections.Generic.IEnumerable{``0})

Returns randomly ordered Enumerable



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
target |

**Returns:**

***
### <a name="l53"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.ToCollection``1(System.Collections.Generic.IEnumerable{``0})

Convert a [`1](https://www.google.cz/search?q=System.Collections.Generic.IEnumerable`1)
to a [`1](https://www.google.cz/search?q=System.Collections.ObjectModel.Collection`1)



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
enumerable |

**Returns:**

***
### <a name="l54"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.OrderBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1},System.Boolean)
[`2](https://www.google.cz/search?q=System.Linq.Enumerable.OrderBy``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1}))
 and [`2](https://www.google.cz/search?q=System.Linq.Enumerable.OrderByDescending``2(System.Collections.Generic.IEnumerable{``0},System.Func{``0,``1}))
 shortcut



Type Param | Description
--- | ---
TSource |
TKey |


Param | Description
--- | ---
enumerable |
keySelector |
descending |

**Returns:**

***
### <a name="l55"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.OrderBy``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.IComparable},System.Func{``0,System.IComparable},System.Func{``0,System.IComparable}[])

Order by multiple properties
http://www.extensionmethod.net/csharp/ienumerable-t/orderby



Type Param | Description
--- | ---
TSource |


Param | Description
--- | ---
enumerable |
keySelector1 |
keySelector2 |
keySelectors |

**Returns:**

***
### <a name="l56"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.OrderBy``1(System.Collections.Generic.IEnumerable{``0},System.Boolean,System.Func{``0,System.IComparable},System.Func{``0,System.IComparable}[])

OrderBy by multiple properties
http://www.extensionmethod.net/csharp/ienumerable-t/orderby



Type Param | Description
--- | ---
TSource |


Param | Description
--- | ---
enumerable |
descending | True if descending
keySelector |
keySelectors |

**Returns:**

***
### <a name="l57"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.Filter``1(System.Collections.Generic.IEnumerable{``0},System.Func{``0,System.Boolean})

Allows you to filter an [`1](https://www.google.cz/search?q=System.Collections.Generic.IEnumerable`1)

http://www.extensionmethod.net/csharp/ienumerable-t/filter



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
list |
filterParam |

**Returns:**

***
### <a name="l58"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.Concat``1(System.Collections.Generic.IEnumerable{``0},``0)

Adds an element to an [`1](https://www.google.cz/search?q=System.Collections.Generic.IEnumerable`1)



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
target |
element |

**Returns:**

***
### <a name="l59"></a> :small_blue_diamond: *Method* Extensions.Linq.LinqExtensions.JoinItems``1(``0,System.String)

Concatenates the members of a constructed [`1](https://www.google.cz/search?q=System.Collections.Generic.IEnumerable`1)

collection of type [String](https://www.google.cz/search?q=System.String)
, using the specified separator between each
member.



Type Param | Description
--- | ---
T |


Param | Description
--- | ---
collection |
separator |

**Returns:**

***




***

## <a name="l95"></a> :red_circle: *Type* Extensions.Xml.XmlExtensions

XML related extensions


***
### <a name="l96"></a> :small_blue_diamond: *Method* Extensions.Xml.XmlExtensions.Beautify(System.Xml.Linq.XDocument)

Formats given XML document



Param | Description
--- | ---
doc |

**Returns:**

***
### <a name="l97"></a> :small_blue_diamond: *Method* Extensions.Xml.XmlExtensions.ToXmlDocument(System.Xml.Linq.XDocument)

Converts [XDocument](https://www.google.cz/search?q=System.Xml.Linq.XDocument)
 to [XmlDocument](https://www.google.cz/search?q=System.Xml.XmlDocument)



Param | Description
--- | ---
xDocument |

**Returns:**

***
### <a name="l98"></a> :small_blue_diamond: *Method* Extensions.Xml.XmlExtensions.ToXDocument(System.Xml.XmlDocument)

Converts [XmlDocument](https://www.google.cz/search?q=System.Xml.XmlDocument)
 to [XDocument](https://www.google.cz/search?q=System.Xml.Linq.XDocument)



Param | Description
--- | ---
xmlDocument |

**Returns:**

***
### <a name="l99"></a> :small_blue_diamond: *Method* Extensions.Xml.XmlExtensions.ToXmlDocument(System.Xml.Linq.XElement)

Converts [XElement](https://www.google.cz/search?q=System.Xml.Linq.XElement)
 to [XmlDocument](https://www.google.cz/search?q=System.Xml.XmlDocument)



Param | Description
--- | ---
xElement |

**Returns:**

***
### <a name="l100"></a> :small_blue_diamond: *Method* Extensions.Xml.XmlExtensions.ToMemoryStream(System.Xml.XmlDocument)

Converts [XmlDocument](https://www.google.cz/search?q=System.Xml.XmlDocument)
 to [Stream](https://www.google.cz/search?q=System.IO.Stream)



Param | Description
--- | ---
doc |

**Returns:**

***