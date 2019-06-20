* [BLAH Protocol rules](#blahp-rules)
* [Classad rules](#classad-rules)

[![](http://imgs.xkcd.com/comics/backslashes.png)](http://xkcd.com/1638/)

### <a name="blahp-rules"><a/> BLAH Protocol rules
In the BLAH protocol the characters with a special meaning are:

1. `<sp>` _(blank)_
1. `\t`   _(tab)_
1. `\n`   _(new line)_
1. `\r`   _(carriage return)_
1. `\`    _(backslash)_

These characters need to be escaped with a backslash when inserted as a literal.<br/>
Note that quotes have no special meaning and need not to be escaped.<br/>
The escaping rules are applied to both input (command lines) and output (result lines and return lines).

### <a name="classad-rules"><a/> Classad rules

I'm not going into general classad quoting rules, as the classad library takes care of handling that. Using the library to insert and extract information to/from a classad should always produce proper values.<br/>
Still, within the job submission classad two attributes use a special quoting rule: **Arguments** and **Environment**.
These attributes are composed of multiple elements (i.e. single argument or single variable assignment), separated by spaces. Single-quotes are used to quote spaces and single-quotes within individual elements. The single-quotes can be used to quote an entire element or just part of one. Within single-quotes, a single-quote that appears in the element must be repeated.

An example:
```
Arguments: a '''b''' 'c d' e' 'f ''''
arg 1: a
arg 2: 'b'
arg 3: c d
arg 4: e f
arg 5: '
```

### Shell rules
TODO