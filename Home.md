Welcome to the Workshop-2019-Minneapolis wiki!

## Questions & Answers (M2 or SAGE)
* _Type your question below_

Receive an answer here (or in a Q&A session)

### Open questions:

* In Sage-8.8 (well actually, Python3), one cannot compare objects of different type. For example
`sorted({"a", 1})` will produce an error message in recent versions of Sage (it produced `[1, 'a']` in older versions). But `sorted` was a trick used in doctests to make sure the output was the same across different machines (`{'a', 1}` might print as `{1, 'a'}` on some machines and `{'a', 1}` on others). What is the correct way to do handle this type of doctest?

* Can someone teach me debugging tricks for Sage/M2?

* Say I'm writing a package, and I introduce a new type, maybe `T = new Type of HashTable`. Suppose I have a method that creates an object of Type `T` with a line like `X = new T from hashTable{ ... }`, and some of the keys in the `HashTable` already appear as keys of existing `M2` objects (keys like `cache` or `degreeList`) but others do not (maybe `myNewKey`). The package will fail to install if `myNewKey` is neither exported nor protected, but there are no such complaints about keys called something like `cache`, which `M2` already "recognizes". What's the correct way to handle the different keys for Types of this form ("getter" methods versus exporting)?

* With the same setup as the above question: If I load the package and make an object `X` of type `T`, and if `myNewKey` is protected, then `X#myNewKey` will throw an error. I feel like this means there are two symbols, both called `myNewKey`, but only one of them is a key in the HashTable `X`. How does `M2` keep track of this? I suspect this involves these "dictionaries" but I've never understood the specifics.

* I'm writing a package and I have a method which takes a module, and stores an additional piece of data in the `cache` of that module with a line like `M#cache#myNewKey = foo`. Do I need to export or protect `myNewKey` in this instance? In practice, I have trouble accessing the value at this key in the cache of `M`, regardless of whether I export the key and try to access it directly, or if I protect the key and write a method in the package to access it. How should I go about doing this? (this might be the same question as above).

* I sometimes see warnings about certains symbols being "shadowed" by symbols in other dictionaries, but I neither understand what these warnings mean nor do I know how to mitigate them. Where can I learn about this?

* If I'm overloading a binary operator like `*` so that it can be applied to my new type `T`, do I have any control over the operator's precedence? Or its left/right associativity? Or are these permanent properties of `*` that cannot be changed? If they can be changed for the overloaded usage, what is the syntax? I've seen the page [here](https://faculty.math.illinois.edu/Macaulay2/doc/Macaulay2-1.14/share/doc/Macaulay2/Macaulay2Doc/html/_parsing_spprecedence_cm_spin_spdetail.html) but it doesn't tell me if or how I can choose my own parsing precedence.

* I would like to make a `net` function for my Type `T` so that the `net` of a particular object of type `T` is the user-specified symbol that refers to the object in question. Similar to how the ring `R = QQ[x,y,z]` will have `net R` return `R`. How does the ring "remember" the symbol `R` that I chose to refer to it? How can I make my types do this?

* In a fresh `M2` session, if I type `AlgebraicSplines`, I see that this is a symbol. But if I type `Polyhedra`, I see that this is a Package. The syntax for loading the splines package is `loadPackage "AlgebraicSplines"`, compared to `loadPackage Polyhedra` (with no quotes). Trying `loadPackage "Polyhedra"` seems to do something, but mostly it throws lots of errors. Why are there these two different packages treated differently, and is it important to do one versus the other? How does one make a `Package` object that `M2` knows about at startup, even if it hasn't been loaded yet?

* What is the difference between a `MethodFunction` and a `FunctionClosure`?

* I've created a new type `T` and wrote a `net` function for it that seems to work fine. In playing with the package, I did something which output a list `L` consisting of 20 objects of type `T`, and got the error: `--error or time limit reached in conversion of output to net`, and the actual output I saw was that 20 objects of `L` with their full hash tables printed out. But when I then do `L / (x -> net x)`, I see what I expected to see in the first place (and it's plenty fast), so I don't see what this "time limit" problem can be.

* I'm using objects of type `T` (`T = new Type of HashTable`) to index variables. When I look at a list of these variables, it prints nicely because I've defined `net T`. But when I make a `matrix` full of these variables, it prints horribly, with the underlying `HashTable` of each variable printed in full. I think I figured out that this is because I also needed a `toString` method for `T`. But I suspect there are many other "standard" methods that `T` needs that I've omitted. Is there a list somewhere of "methods you should always definitely implement for your new types" ?

* How do you determine what the current ring is in M2?

* I have a type `T`, and I've implemented `T ? T`. When I take an object `X` of type `T` and do `X ? X`, the output is

`o1 = ==`

`o1 = Keyword`

But when I try `X == X` I get the error `no method for binary operator == applied to objects`. Can I use my `?` to implement `==`?

* Can someone please show me how to use Sage and M2 together? --Josephine

* How do `Dictionary`s work in M2?

### Answered questions:
* _How to install M2 under Windows?_

One way is described [here](https://gist.github.com/eivan/cab0b0a29eebd91d767ea6ad7448368e).
It also should be possible to compile M2 from sources in the LSW (Linux subsystem for Windows)

* _Can you post an intro M2 tutorial (from Monday)?_

Here it is: [intro for beginners](https://github.com/Macaulay2/Workshop-2019-Minneapolis/blob/master/intro-tutorial.m2)