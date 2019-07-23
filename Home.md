Welcome to the Workshop-2019-Minneapolis wiki!

## Questions & Answers (M2 or SAGE)
* _Type your question below_

Receive an answer here (or in a Q&A session)

### Open questions:

* In Sage-8.8 (well actually, Python3), one cannot compare objects of different type. For example
`sorted({"a", 1})` will produce an error message in recent versions of Sage (it produced `[1, 'a']` in older versions). But `sorted` was a trick used in doctests to make sure the output was the same across different machines (`{'a', 1}` might print as `{1, 'a'}` on some machines and `{'a', 1}` on others). What is the correct way to do handle this type of doctest?

* Can someone teach me debugging tricks for Sage/M2?


### Answered questions:
* _How to install M2 under Windows?_

One way is described [here](https://gist.github.com/eivan/cab0b0a29eebd91d767ea6ad7448368e).
It also should be possible to compile M2 from sources in the LSW (Linux subsystem for Windows)

