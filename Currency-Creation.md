Currency config files are stored under `[server directory]/config/currencies`, as `[name].currency` files.

They are formatted as HOCON files, which is like JSON but not quite!

## Sample

```javascript
bigNumSeparator {
    color=gray
    text=","
}
displayName {
    color=aqua
    text=Fedorian
}
identifier="currency:fedorian"
pluralDisplayName {
    extra=[
        {
            color=aqua
            text=Fed
        },
        {
            color="dark_gray"
            obfuscated=true
            text=ori
        },
        {
            color=aqua
            text=ans
        }
    ]
    text=""
}
rightSideSymbol=true
symbol {
    color=aqua
    text="f$"
}
valueFormat {
    color="dark_gray"
    text=""
}
valueScale=3
```

## Descriptions

### `bigNumSeparator`
A text object which is a sperator that is placed every so often (specified by valueScale) after the decimal point. Usually this is a comma or a period. I.e. `7[bgs]654[bgs]321.123456789`. The formatting (not symbol) is also carried over to the decimal point.

The decimal point is not customizable at this time. Request it in an issue if you want it to be so!

### `displayName`
A text object that is the display name of the currency. I.e. `Deposited $1 [displayName] into your account`

### `identifier`
This is the a string which holds the identifier of the currency, i.e. if you are referencing it from a plugin or from the chat commands. I.e. `/pay [user] 200 [identifier]`

### `pluralDisplayName`
A text object that is the plural display name of the currency. I.e. `Desposited $200 [pluralDisplayName] into your account`

### `rightSideSymbol`
Whether or not the symbol is on the right side. Default is false. I.e. case true: `100$` case false: `$100`

### `symbol`
A text object which represents the symbol of the currency. I.e. `Deposited [symbol]100 [currency] into your account`

### `valueFormat`
A text object which holds the format of the value (numbers). The text part is not used, but is recommended to be an empty string.

### `valueScale`
A number which represents the scale of how many digits to skip before putting a `bigNumSeperator` in.