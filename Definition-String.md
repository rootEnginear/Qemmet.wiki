The definition string is a way to create a simple substitution in your Qemmet string. Once again, it's totally optional but can help your development greatly. the definition string is a string in a syntax of:
```
[<name>=<meaning>[,<name>=<meaning>]...]
```

As you can see from the syntax, the definition string can consist of one or multiple definitions. Since it evaluates from left to right, it can be used as an alternative way of the repeat syntax. The `name` can also be the same as the available gates as it gets substitute before the gate evaluation. Although the definition string will be executed after the string preprocessors, the string preprocessors are applied to the whole string which includes this part; you don't have to worry about your syntax sugars. However, this can lead to unintentional side effects if the name includes a trailing number, so it's advised not to include any number after the `name` even if it's perfectly fine.

### Definition String Examples
```
;;a;a=xhx // ;;xhx
;;htesty;test=zz // ;;hzzy
;;p82;p8=p[pi/8] // ;;p[pi/8]2

// using a gate as the name
;;xy;x=xxx,y=hh // ;;xxxhh

// using with string preprocessors
;;'ht'*3;t=ccx // ;;hccxhccxhccx
;;fhf;f=x1-4 // ;;x1 2 3 4hx1 2 3 4

// using a substitution as a repeat syntax
;;a;a=bb,b=xxx // ;;bb -> ;;xxxxxx
;;ab*2a;a=xb,b=hy // ;;abba -> ;;xbbbxb ->;;xhyhyhyxhy

// Side effects from naming the `name` with a trailing number
;;b3-1;b3=ccx // b3 2 1 -> ccx 2 1 (missing 1 qubit)
;;b3-1;b3=ccx1 // b3 2 1 -> ccx1 2 1
;;'a1'*4-3;a1=x // a1a1a1a1-3 -> a1a1a1a1 2 3 -> xxxx 2 3
;;a1*3-1;a1=x // a111-3 -> a111 110 109 ... 3 2 1 -> x11 110 109 ... 3 2 1 (that's a lot of qubits)
```