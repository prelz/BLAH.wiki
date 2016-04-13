### Classad rules


### BLAHP rules
In the BLAH protocol, quotes have no special meaning and need not to be escaped.
The characters with a special meaning are:

1. `<sp>` _(blank)_
1. `\t`   _(tab)_
1. `\n`   _(new line)_
1. `\r`   _(carriage return)_
1. `\`    _(backslash)_

These characters need to be escaped with a backslash when inserted as a literal.

Both the commands received and the results sent by the blahp daemon are formatted according to this rule, so both an encoding and a decoding function are needed by the daemon.
 
### Shell rules