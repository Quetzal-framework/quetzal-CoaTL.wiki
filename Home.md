# Introduction

Quetzal provides abstractions helping to implement coalescence-based programs,
and implements these abstractions using modern C++ style.
This style can be puzzling if you come from C or if you are used to think at C++ as "C with classes".

This page is aims at illustrating the benefits of abstraction with real-case questions
arising from coalescence study. Hopefully it will give you some useful tips
to quickly jump into Quetzal.

If you are unfamiliar with modern C++ style for building abstractions (iterators, lambdas,
auto type inference, compile-time versus runtime polymorphism etc...), you should probably first check
[this page](https://msdn.microsoft.com/en-us/library/hh279654.aspx): this will give
you an overview of the main points of modern C++.

If you want to know more about modern C++, some useful resources are listed [here](https://stackoverflow.com/questions/388242/the-definitive-c-book-guide-and-list).

If you are fine with modern C++, you still could be interested by some Quetzal
features exposed here (check the source code).

Of course feel free to contact us for any feedback or improvements !

# Implementation details and abstractions

> Imagine you sampled gene copies at time t, and you want to simulate a one-generation
step of coalescence in a standard Wright-Fisher model of size N.

Did you get it ? Yes ? Are you sure, really ? :wink:

You surely intuitively understood what is meant by _gene copies_, _generation_
and _coalescence_. Interestingly you did not ask yourself :

* if the gene copies were integers or character strings.
* if time was encoded using JJMMYY, JJMMYYYY or a simple integer.
* what was the exact meaning of a coalescence event in terms of data manipulation.

Do not panic, your (absence of) reaction was perfectly fine ! :relieved: You abstracted
all these details away, because they are irrelevant for having a good understanding
of the general problem.

These details are called **implementation details**.

Actually, focusing on implementation details can greatly hit the quality of your code,
in terms of robustness, efficiency, extensibility, readability and intellectual
overhead ! :fearful:

Writing code without specifying these implementation details is called **abstraction**.
This can help you to build programs better and faster.

**Why ?**

We humans are much more comfortable with abstract concepts, whereas computers
are very good at handling intimidating number of details.
You will surely feel at ease when manipulating concepts tightly linked with your
research topics (landscape, nodes, mergers, distributions...), but you are certainly not interested in fearsome internal details of the computer (integers and bits, arrays, adresses...).

Modern C++ offers ways to reconcile these two different worlds making possible
to write efficient code with very pleasant levels of abstraction.

> Tip: Abstraction allows you to focus on your problem coalescence, landscape,
or geographical coordinate vocabulary without caring about pointers, tables,
lists, or other changing details as geographical projection system.

# Consequences in Quetzal design

We do not need to precise _implementation details_ too early, because :
1. details are useless when defining or manipulating general concepts
(such as coalescence algorithms).
2. details have the bad habit to be very case specific
(for sure you will want a different representation of gene copies than your colleague!).
3. details use to change **very** frequently, while your general purpose stay quite unchanged.

Because we can not anticipate what you will want, we used **abstract interfaces**
in Quetzal for letting you great freedom in defining the data structures
you use in the coalescence process and the operations used for reconstructing
the genealogy.
You will be totally fine at finding optimal (but case-specific) implementation
details for solving your problem efficiently ! :+1:

We do that using generic programming with templates.

> In two words : we give you the general algorithm, you supply the specific-case data.

You could think that we are imposing you more work. Actually, it's the reverse:
we alleviate you from the tedious task to copy and paste ten times the same
algorithm changing some minor intern details (with all the potential bugs and
the maintenance burden that could arise from such major code duplication).

# Conclusion

> You can tackle an open-ended number of situations using the same algorithm,
without loss of efficiency, if you provide the data to treat and the way you want
the algorithm to manipulate them.
> Keep in mind that details use to change frequently, whereas the general purpose
of your program will not change. Abstraction can help you in writing code that
is able to resist these changes.

Modern C++ can be a bit strange at first glance for those used to older styles,
but it has enormous advantages. If you are not familiar, do not give up,
just keep reading, learning, coding, you will discover awesome features ! :wink:
