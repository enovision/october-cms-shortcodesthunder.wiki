## alert

Easy way to create an colored alert to draw the attention of your audience.

![](../images/alert.png)

## Usage ##

```
[alert type="info" class="more classes"]This is an alert[/alert]
```

## Specifications ##

| shortcode | optional | optional  | ] | content | /shortcode  |
| --- | --- | --- | --- | ---| ---|
| `[alert`  | `[type="{type}"]`  | `class="{classes}"` | ]  | {content} |  `[/alert]` |


### type

Gives the alert a style according to the bootstrap color standard schemes

|||
| --- | --- |
| type | string |
| required | no |
| default | "info" |
| values | primary, success, danger, warning, info |


### class

Additional classes added to the alert

|||
| --- | --- |
| type | string delimited by ' ' (blank) |
| required | no |
| default | blank ('') |
| values | `class="more than one class"` |