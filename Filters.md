# Filters

Whenever an Event occurs, all of the Filters you defined in a Chain get executed with the data the Event provided. Only if the Event passes all of the Filters, the configured Actions in this Chain get then executed.

### Examples

```
{{test eq .text "abc"}}
```
This test passes when the Event parameter ```text``` is equal to ```abc```.

```
{{test Contains .text "abc"}}
```
This test passes when the Event parameter ```text``` contains ```abc```.

```
{{test HasPrefix .text "abc"}}
```
This test passes when the Event parameter ```text``` starts with ```abc```.

```
{{test HasSuffix .text "abc"}}
```
This test passes when the Event parameter ```text``` ends with ```abc```.

```
{{test eq (ToLower .text) "abc"}}
```
This test passes when the Event parameter ```text``` in lower-case is equal to ```abc```.

```
{{test eq (ToUpper .text) "ABC"}}
```
This test passes when the Event parameter ```text``` in upper-case is equal to ```ABC```.
