```ebnf
file = [preamble], tests ;

test-case-delimiter = "===", {'^\n'}, "\n" ;
input-output-delimiter = "---", {'^\n'}, "\n" ;

preamble = [void], config, test-case-delimiter ;
void = [void], test-case-delimiter | [void], space, "\n", test-case-delimiter ;
config = {key-value-pair, "\n"} ;
key-value-pair = ['^=', {'^='}], "=", {'^\n'}, "\n" ;

tests = [void], {utf8},  ... /* Work in progress */
```