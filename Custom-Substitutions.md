TextSubstitutions allows users to create custom substitutions that behave the same as the built-in substitutions. `ts_customSubstitutions.jsx` is provided as a framework to build upon when creating substitutions. Custom substitutions are used in the same way as built-in ones - wrapped in double brackets and written in a supported metadata field.

Substitutions may be in any valid `.jsx` file inside the `StartupScripts` directory, but they must be in an array called `tsCustomSubstitutions`. This is an array of objects that take the form:
```js
{
    target: "<text>",
    replacement: "<text>",
    recursions: <integer>
}
```
- `target` is a lowercase string that represents the text to be replaced. **For full compatibility, this string should be fully lowercase.** If multiple objects have the same `target`, the first will be used. Custom substitutions cannot override built-in ones.
- `replacement` is the string that will replace the target. It can contain other substitution targets - if it does, make sure that `recursions` is set to `1`.
- `recursions` is a non-negative integer that indicates the number of times the program should recursively check `replacement` for substitutions. If `replacement` does not contain any other substitutions, this should be `0`. If it does have substitutions, it should be `1`. Unless you're doing something weird (your replacement text contains other substitutions that *do not* have recursion enabled), this should not need to be greater than 1.

Objects in the array should be separated with commas.

## Examples

### Example 1
```js
{
    target: "thebestpizza",
    replacement: "hawaiian",
    recursions: 0
}
```
This would cause the text `[[theBestPizza]]` to be replaced with `hawaiian`.

### Example 2
```js
{
    target: "shortlocation",
    replacement: "[[mCity]], [[mState]]",
    recursions: 1
}
```
If the file's IPTC City and State fields are set to San Francisco and California, respectively, this would cause `[[shortLocation]]` to be replaced with `San Francisco, California`. Note that `recursions` is set to `1` because `replacement` contains other substitutions

### Example 3
```js
{
    target: "shortlocation",
    replacement: "[[mCity]], [[mState]]",
    recursions: 1
},
{
    target: "timeplace",
    replacement: "Taken on [[tDatePretty]] in [[shortLocation]].",
    recursions: 1
}
```
For a photo taken on 2024-01-20 with the IPTC City and State fields set to San Francisco and California respectively, this would cause `[[timePlace]]` to be replaced with `Taken on January 20, 2024 in San Francisco, California`. Note that the second object does not need a `recursions` level greater than 1 despite the replacement containing a substitution (`shortlocation`) that contain substitutions because that substitution itself has a recursion level of `1`, ensuring that all substitutions get replaced.