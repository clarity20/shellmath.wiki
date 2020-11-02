Now for a few words about runtime efficiency, an important secondary goal of `shellmath`.

In his [Advanced Bash Scripting Guide](https://tldp.org/LDP/abs/html/optimizations.html)
Cooper lays down a series of bash scripting optimization guidelines.
In the interest of achieving top performance, we've tried to follow these
principles in `shellmath`. 

To avoid calling out to external programs it takes some unconventional maneuvers. 
The key idea behind `shellmath` is that we can eliminate call-outs to calculator programs 
if we trouble ourselves to string-parse numeric values down to 
their integer and fractional parts, apply the "double-parentheses" arithmetic 
operators to the parts, and recombine the results, all with the help of some string 
manipulation to touch up the rough edges. So it comes down to string 
manipulation. To clean that up we would need to work around `cut`, 
`sed`, `grep`, and the like. So we start with the `printf` builtin, the `+=` 
concatenation operator, and vanilla in-place string construction. Add the 
regex match operator `=~` and its unsung companion, the shell variable 
`BASH_REMATCH`. Finally, toss in the quick-on-the-fly string 
operators (`${s/x/y}`, `${s##x}`, and the like). Check the source code to see how I 
managed with these tools, even if stretching them in places where necessary.

(Incidentally, an older project of mine, [fasder](https://github.com/clarity20/fasder), 
employs these and other techniques to eliminate subprograms for different purposes.)

Another key optimization in `shellmath` is its use of global storage to capture 
the side effects of function calls so they do not need to be subshelled. A few
small wrapper functions provide a safe, canonical means to achieve this. But in
fulfilling such a vital function they introduce a new common execution path that 
should itself be scrutinized for optimality.

`shellmath` is small enough that we can feasibly make the common execution
paths fast without employing a full-fledged profiler. Besides, profilers
for bash are in short supply (if any exist at all). A few basic profiling
techniques can be found [here](https://stackoverflow.com/questions/5014823/how-to-profile-a-bash-shell-script-slow-startup). 
In the case of `shellmath` an _ad hoc_ analysis with function tracing identified the 
aforementioned small wrapper functions as the highest-frequency code path; a final
performance squeeze was obtained by minimizing calls to the `eval` builtin:
```
    for ((_i=1; _i<=$#; _i++)); do
        evalString+=${!_i}="${__shellmath_storage[_i]}"" "
    done

    eval "$evalString"
```
and rewriting the single-iteration case as a one-liner function.

Timing experiments on `faster_e_demo.sh` have shown the add and divide APIs cost 
about .0015ms on average when running on my laptop running minGW over Windows 10.
An opportunity to speed up [multiplication](https://github.com/clarity20/shellfloat/issues/12)
has also been identified.

As always, the costs of program startup, code "sourcing," and code 
interpretation are beyond our control.

The truly adventurous and the morbidly curious could profile the bash source 
code. As bash is written in C, there are [good tools for that](http://valgrind.org/).
In the spirit of all good mathematicians, I'll leave that as an exercise for the reader.
