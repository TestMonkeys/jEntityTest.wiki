There are different comparison strategies that can be applied on a field, by using a specific annotation. Below is the complete list:

# Default Comparison
If a field has no annotations defining the comparison strategy - a default strategy will be applied. 

# IgnoreComparison
By annotating a field with '@IgnoreComparison' - the comparison will completely ignore the field. This is useful on fields that are generated during object creation.

# StringComparison
The string comparison strategy allows custom comparison for String fields, specifically it contains three parameters:
* boolean caseSensitive (default true) - if set to false - will ignore the case while comparing the strings
* boolean trim (default false) - if set to true - will trim both strings before comparison
* char[] ignoreCharacters (default {}) - will remove any occurance of the specified characters before comparison.

This comparison strategy is useful for cases when the actual field might be altered, to contain newLine characters, or contains additional spaces before or after.

# DateTimeComparison
DateTime comparison allows setting an allowed delta between the values. This can be useful when checking timestamps created on server, by setting the delta to a few seconds. It can be customized with the following parameters:
* int delta (default 0) - delta value
* ChronoUnit unit (default ChronoUnit.SECONDS) - delta unit

# ChildEntityComparison
In case the model contains a field that is itself a model - it must be annotated with `@ChildEntityComparison` so that JEntityTest can pick it up for comparison. In case the annotation is lacking - it will be compared by the standard equals method.

# ChildEntityListComparison
For lists - the following annotation can be used: `@ChildEntityListComparison`, this will compare generic lists, either of primitive types or models.

