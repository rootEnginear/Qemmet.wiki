The string preprocessors are a transformer that will transform the whole Qemmet string if a particular syntax is found. These syntaxes are totally optional for your Qemmet string, but can improve the ease of development and your development time considerably. Qemmet includes 3 string preprocessors:
1. String Repeat Syntax
2. Character Repeat Syntax
3. and Range Syntax
They will execute as the first thing after a Qemmet string is entered in specified order.

## String Repeat Syntax
The string repeat syntax allows you to repeat a chunk of your circuit by this syntax:

```
'<string>'*<repeat_number>
```

The syntax will repeat the string inside of a pair of single quotes as much as specified in `repeat_number` section. Inside of the `string` section, there must not be any `'` presented. However, the syntax can be nested inside of itself as long as the pattern is match-able. It will then execute from the innermost matched pattern and outward until the result is no longer changed (no pattern of this syntax is matched). After the execution, if any `'` is present, the preprocessor will remove them. This process however, will not affect `*` since it's required by character repeat syntax.

### String Repeat Syntax Examples
```
Pa's'*2ive // Passive
L'ol'*3 // Lololol
x'h'z'*2y'*2 // xhzzyhzzy
```

## Character Repeat Syntax
The character repeat syntax allows you to repeat a character by this syntax:

```
<character>*<repeat_number>
```

The syntax will repeat a single character in front of an `*` by the number of `repeat_number` section. The `character` can be any character includes the `*` itself, since it's currently not useful in any cases. After the execution, if any `*` is present, the preprocessor will remove them *except* `*` found in `[...]` to preserve the calculation (in the other word, no repeat syntax for parameters, sorry!).

### Character Repeat Syntax Examples
```
Bas*2o*2n // Bassoon
Pas*2ive // Passive
```

The character repeat syntax can be used together with the string repeat syntax. Please keep in mind that the string repeat syntax will be executed first, then the character repeat syntax.

### String and Character Repeat Syntax Examples
```
'lo*3l '*2 // lo*3l lo*3l -> loool loool
'me'*2*3 // meme*3 -> memeee
```

## Range Syntax
The range syntax allows you to expand a specified range into space-separated number by this syntax:

```
<start>-<end>
```

Both `start` and `end` are each a positive integer, but are not required to go from minimum to maximum or vice versa. After the execution, if any `-` is present, the preprocessor will remove them.

### Range Syntax Examples
```
1-5 // 1 2 3 4 5
5-1 // 5 4 3 2 1
9-12 // 9 10 11 12
12-9 // 12 11 10 9

h1-3ccx3-1 // h1 2 3ccx3 2 1
```

Please note that the range syntax will be executed the last of all preprocessors.
```
'x1'*3-5 // x1x1x1-5 -> x1x1x1 2 3 4 5
'x1-5'*3 // x1x1x1-5 -> x1 2 3 4 5x1 2 3 4 5x1 2 3 4 5
```

## Measurement Arrow Syntax
Please see [Measurement Arrow Syntax](https://github.com/rootEnginear/Qemmet/wiki/Measurement-Instruction#measurement-arrow-syntax) section in Measurement Instruction page.