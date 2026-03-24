For each filter, you will have to choose which part of the notifications to target, and enter one or two regex patterns to be used while matching. You can target the title, or the content, or either, or both. If you choose to target both, you will have to enter two patterns.

Let's say you wish to target notifications titles of the format "Charging started (27 m until full)". This can be achieved using several patterns.

#### Contains a certain string somewhere

```regex
Charging
```

```regex
until full
```

> [!CAUTION]
> This is usually too broad/generic: it may match notifications that you don't wish to match. Prefer a more specific pattern.

#### Starts or ends with a certain string

```regex
^Charging started
```

```regex
until full\)$
```

> [!IMPORTANT]
> Parentheses must be escaped.

#### Exactly matches a certain string

```regex
^Charging started \(27 m until full\)$
```

> [!WARNING]
> This will not match, for instance, "Charging started (37 m until full)".

#### Exactly matches a certain string but with one flexible section

```regex
^Charging started \(.* until full\)$
```

***

Here are some other templates you may find useful:

#### Contains one one or more strings from a list

```regex
keyword|another string|yet another
```

#### Doesn't contain a certain string anywhere

```regex
^(?!.*(your string))
```

#### Doesn't contain any string from a list

```regex
^(?!.*(keyword|another string|yet another))
```

#### Contains an emoji

```regex
\p{Emoji}
```

> [!NOTE]
> This is a custom helper implemented in NotiFilter. The behavior and usage is similar to `\d` and `\s`.

#### Matches a certain string but ignores case

```regex
(?i)your string(?-i)
```

> [!NOTE]
> Other [mode-modifiers](https://www.rexegg.com/regex-quickstart.php#modifiers) can also be used. Test your pattern in the playground linked below.

***

Use these templates to build your own pattern. You can visit [rexegg.com](https://www.rexegg.com/regex-quickstart.php#ref) to learn regex (refer to the Java engine), and [regexr.com](https://regexr.com/) to build & test patterns. For advanced patterns, it might be a good idea to test against the actual Kotlin regex engine, which you can do in [this](https://pl.kotl.in/V6tvyu0vC) playground.

If you're having difficulty targetting certain notifications, you can [raise an issue](https://github.com/BURG3R5/NotiFilter/issues/new?template=BLANK_ISSUE) describing your situation.