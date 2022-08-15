## Programming language: Python

To be fair, a big reason Icepool is in Python is simply because I'm familiar with it. However, I do think Python has a lot going for it:

* Popularity. As of 2022 Python seems to be held by most to be one of the top two most popular programming languages. This has several benefits:
  * People are more likely to already know the basic syntax.
  * There is a large ecosystem of existing and future packages that could be used with Icepool.
* Favorable syntax.
  * The culture favors elegance in syntax.
  * Support for operator overloading.
* Favorable language features.
  * Integers are arbitrary-precision by default.
  * Standard library provides much utility.
* No need for compilation.
* Runnable on the Web via Pyodide without any explicit installation process.

## Quantity datatype: Exact BigInts



## Icecup plotting: Chart.js

At first I was thinking to use Matplotlib for this purpose, which is easy to access via Pyodide. However, there are two problems:

* Matplotlib takes a long time to load.
* Matplotlib takes a long time to plot.

So I ended up using Chart.js instead.
