## About

Provide capability to convert enums to some other types.

## Namespace

```text
Loby.AspNetCore.Helpers
```

## Convert enum to select list

Since enums are constant and they are commonly used on web pages as select list `(Microsoft.AspNetCore.Mvc.Rendering.SelectList)`, its essential to have some functions to do this conversion. These functions are:

```csharp 

SelectList ToSelectList<T>();
SelectList ToSelectList<T>(object selectedValue);

```

A simple conversion would be like:

```csharp 

enum DayOfWeek
{
    [Description("First day of the week.")]
    Monday = 1,

    [Description("Second day of the week.")]
    Tuesday = 2,

    [Description("Third day of the week.")]
    Wednesday = 3,

    [Description("Fourth day of the week.")]
    Thursday = 4,

    [Description("Fifth day of the week.")]
    Friday = 5,

    [Description("Sixth day of the week.")]
    Saturday = 6,

    [Description("Seventh day of the week.")]
    Sunday = 7,
}

SelectList DayOfWeekSelectList = EnumParser.ToSelectList<DayOfWeek>();

```

This function returns a new instance of `Microsoft.AspNetCore.Mvc.Rendering.SelectList` that is created based on enum type `T` which the select list item value is the number assigned to each enum field and the text is `System.ComponentModel.DescriptionAttribute.Description`, if it's defined; otherwise the name of enum field.

In most case we have a default selected item in select list. it can be set using another override of this function. See the below sample:

```csharp 

enum DayOfWeek
{
    [Description("First day of the week.")]
    Monday = 1,

    [Description("Second day of the week.")]
    Tuesday = 2,

    [Description("Third day of the week.")]
    Wednesday = 3,

    [Description("Fourth day of the week.")]
    Thursday = 4,

    [Description("Fifth day of the week.")]
    Friday = 5,

    [Description("Sixth day of the week.")]
    Saturday = 6,

    [Description("Seventh day of the week.")]
    Sunday = 7,
}

SelectList DayOfWeekSelectList = EnumParser.ToSelectList<DayOfWeek>(selectedValue: 4);

```

