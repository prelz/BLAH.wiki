![](http://imgs.xkcd.com/comics/backslashes.png)


### Classad rules


### BLAHP rules
In the BLAH protocol the characters with a special meaning are:

1. `<sp>` _(blank)_
1. `\t`   _(tab)_
1. `\n`   _(new line)_
1. `\r`   _(carriage return)_
1. `\`    _(backslash)_

These characters need to be escaped with a backslash when inserted as a literal.<br/>
Note that quotes have no special meaning and need not to be escaped.<br/>
The escaping rules are applied to both input (command lines) and output (result lines and return lines).
 
### Shell rules
