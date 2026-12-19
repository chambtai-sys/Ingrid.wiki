# Formula Reference

Start a cell with `=` to write a formula. Function names are case-insensitive, arguments are separated with commas, and text values use double quotes: `=IF(A1>0, "yes", "no")`.

## References and ranges

| Form | Meaning | Example |
| --- | --- | --- |
| `A1` | A single cell on the same sheet. | `=A1+B1` |
| `A1:B9` | A rectangular range. | `=SUM(A1:B9)` |
| `Sheet2!A1` | A cell on another sheet. | `=Sheet2!A1` |
| `Sheet2!A1:B9` | A range on another sheet. | `=SUM(Sheet2!A1:B9)` |

Whole-column and whole-row references such as `A:A` or `1:1` are not supported; use an explicit range instead.

## Functions

### Math and statistics

| Function | Syntax | Description |
| --- | --- | --- |
| `SUM` | `SUM(value, ...)` | Adds numbers and ranges. |
| `AVERAGE` | `AVERAGE(value, ...)` | Arithmetic mean of numbers. |
| `COUNT` | `COUNT(value, ...)` | Counts numeric cells. |
| `COUNTA` | `COUNTA(value, ...)` | Counts non-empty cells. |
| `MIN` | `MIN(value, ...)` | Smallest number. |
| `MAX` | `MAX(value, ...)` | Largest number. |
| `PRODUCT` | `PRODUCT(value, ...)` | Multiplies numbers. |
| `MEDIAN` | `MEDIAN(value, ...)` | Middle value of a set of numbers. |
| `ROUND` | `ROUND(number, digits)` | Rounds to the given number of decimal places. |
| `ABS` | `ABS(number)` | Absolute value. |
| `INT` | `INT(number)` | Rounds down to the nearest integer. |
| `MOD` | `MOD(number, divisor)` | Remainder after division. |
| `POWER` | `POWER(number, exponent)` | Raises a number to a power. |
| `SQRT` | `SQRT(number)` | Square root. |

### Text

| Function | Syntax | Description |
| --- | --- | --- |
| `UPPER` | `UPPER(text)` | Converts text to uppercase. |
| `LOWER` | `LOWER(text)` | Converts text to lowercase. |
| `TRIM` | `TRIM(text)` | Removes leading, trailing and repeated spaces. |
| `LEN` | `LEN(text)` | Number of characters. |
| `LEFT` | `LEFT(text, count)` | First characters of text. |
| `RIGHT` | `RIGHT(text, count)` | Last characters of text. |
| `MID` | `MID(text, start, count)` | Characters from the middle of text. |
| `CONCAT` | `CONCAT(value, ...)` | Joins values into one string. |
| `VALUE` | `VALUE(text)` | Converts numeric text to a number. |
| `TEXT` | `TEXT(value, format)` | Formats a value as text. Supported formats: `0`, `0.00`, `#,##0`, `#,##0.00`, `0%`, `0.00%`, `$#,##0.00`, `yyyy-mm-dd`, `dd/mm/yyyy`, `mm/dd/yyyy`. |

### Logic

| Function | Syntax | Description |
| --- | --- | --- |
| `IF` | `IF(condition, value_if_true, value_if_false)` | Returns one value or the other. |
| `IFERROR` | `IFERROR(value, fallback)` | Returns the fallback when the value is an error. |
| `AND` | `AND(condition, ...)` | `TRUE` when every condition is true. |
| `OR` | `OR(condition, ...)` | `TRUE` when any condition is true. |
| `NOT` | `NOT(condition)` | Reverses a logical value. |

### Conditional aggregates and lookup

Criteria support comparison operators and wildcards, for example `">100"`, `"<>paid"` or `"a*"`.

| Function | Syntax | Description |
| --- | --- | --- |
| `COUNTIF` | `COUNTIF(range, criteria)` | Counts cells matching the criteria. |
| `SUMIF` | `SUMIF(range, criteria, [sum_range])` | Adds cells matching the criteria. |
| `AVERAGEIF` | `AVERAGEIF(range, criteria, [average_range])` | Averages cells matching the criteria. |
| `VLOOKUP` | `VLOOKUP(lookup_value, table_range, column_index, [exact])` | Finds a value in the first column of a range and returns a value from the same row. Exact match is the default. |

### Date and time

| Function | Syntax | Description |
| --- | --- | --- |
| `TODAY` | `TODAY()` | Today's date. |
| `NOW` | `NOW()` | Current date and time. |

## Error values

| Error | Meaning |
| --- | --- |
| `#DIV/0!` | Division by zero, or an average of no numbers. |
| `#NAME?` | Unknown function or name. |
| `#REF!` | Reference to a sheet or cell that does not exist. |
| `#VALUE!` | Wrong type of value, such as text where a number is required. |
| `#NUM!` | Invalid numeric result, such as `SQRT(-1)`. |
| `#N/A` | Lookup value not found, for example in `VLOOKUP`. |
| `#CIRC!` | Circular reference: the formula depends on itself. |

Wrap a formula in `IFERROR` to show a friendly fallback instead of an error.

## Examples

```text
=SUM(B2:B9)
=AVERAGE(B2:B9)
=IF(B2>1000, "over budget", "ok")
=COUNTIF(C2:C20, "paid")
=SUMIF(C2:C20, "paid", B2:B20)
=AVERAGEIF(C2:C20, ">0")
=IFERROR(VLOOKUP(A2, Prices!A1:B20, 2), "not found")
=Sheet2!A1 + Sheet2!B1
=CONCAT(UPPER(A2), " — ", TEXT(B2, "$#,##0.00"))
=ROUND(SQRT(POWER(A2, 2) + POWER(B2, 2)), 2)
=TODAY()
```