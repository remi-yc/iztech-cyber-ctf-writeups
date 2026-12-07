# 2warm

## Category
General Skills
## Problem Statement
>Can you convert the number 42 (base 10) to binary (base 2)?
## Nerde takıldık?

## Ne öğrendik?
## Solution
When we simply `cat` this file in the shell to find the flag, we are met with a lot of random noise. Here,we can use a `grep` command. What `grep` does is it filters for a specific expression in a plain-text. We know that picoCTF flags are all in the format of picoCTF{...}, so we can grep for the expression `picoCTF`. Specifically, we would do `cat file | grep picoCTF`. 
## Flag
`picoCTF{grep_is_good_to_find_things_bf6aec61}`

