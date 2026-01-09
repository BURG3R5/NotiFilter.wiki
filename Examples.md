Filters will be triggered if either the notification's title or its body matches against the patterns.

Let's say you wish to target notifications with titles of the format "Charging started (27 m until full)". This can be targeted using several patterns.

#### Contains a certain keyword at any location

```regex
Charging
```

```regex
until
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

Use these templates to build your own pattern. You can visit [regexr.com](https://regexr.com/) to learn regex, as well as build & test patterns.