The `shellfloat` project would not be complete without a short discussion 
of runtime performance. 

`shellfloat` was built with efficiency in mind, subject to the constraints of 
bash. Cooper lays down a series of bash scripting optimization techniques in his 
[Advanced Bash Scripting Guide](https://tldp.org/LDP/abs/html/optimizations.html). 
In the interest of achieving top performance, we've tried to follow these 
principles in `shellfloat`. 

To avoid calling out to external programs takes creative use of the alternatives. 
The key idea behind `shellfloat` is that we should be able to implement decimal 
arithmetic strictly within the shell by string-parsing numeric values down to 
their "integer-like" parts, applying the "double-parentheses" arithmetic 
operators, and recombining the results, all with the help of some string 
manipulation to touch up the rough edges. So the basic idea "should" work. 

As builtin operators the double-parentheses operators are reliably fast. Turning 
our attention to string manipulation, we need to work around the usual practice 
of relying on `cut`, `sed`, `grep`, and so on. It turns out we can do everything 
we need to do with a small toolbox of alternatives that begins with the `printf` 
builtin, the `+=` concatenation operator, and vanilla in-place string construction. 
Add the regex match operator `~=` and its (unsung) companion, the shell variable 
`BASH_REMATCH`. Finally, round things out with the quick-on-the-fly string 
operators (`${s/x/y}`, `${s##x}`, and the like) and we're set.

(Incidentally, an older project of mine, [fasder](https://github.com/clarity20/fasder), 
employs these and other techniques to optimize bash for different purposes.)

Another key optimization in `shellfloat` is its use of global storage to capture 
the side effects of function calls so they do not need to be subshelled. A pair of 
small wrapper functions provides a safe, canonical means of working with this 
storage.

With a project as small as `shellfloat` one does not usually resort to sophisticated
profilers to identify critical subsections of code in order to "make the common case 
fast." Besides, profilers for bash are in short supply (if any exist at all), though 
a brief discussion of techniques can be found [here](https://stackoverflow.com/questions/5014823/how-to-profile-a-bash-shell-script-slow-startup). 
For `shellfloat` an _ad hoc_ analysis identified the aforementioned "small wrapper 
functions" as high-execution code, and compressing multiple `eval`s into a single 
command made a difference:
```
    for ((_i=1; _i<=$#; _i++)); do
        evalstring+=${!_i}="${__shellfloat_storage[_i]}"" "
    done

    eval "$evalstring"
```

Timing experiments on `faster_e_demo.sh` have shown the add and divide APIs cost 
about .0015ms on average when running on my laptop running minGW over Windows 10.
An opportunity to speed up [multiplication](https://github.com/clarity20/shellfloat/issues/12)
has also been identified.

As always, the costs of program startup, code "sourcing," and code 
interpretation are simply the cost of doing business.

The truly adventurous and the morbidly curious could profile the bash source 
code. Written in C, there are [good tools for that](http://valgrind.org/).
I leave that as an exercise to the reader, and hereby append my personal seal 
of approval to `shellfloat`.
