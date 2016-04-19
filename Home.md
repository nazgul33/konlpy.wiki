# This is a Py4J fork of KoNLPy by Lucy Park.

## Download prebuilt egg file for python 2.7
[konlpy-0.4.4-py2.7.egg](https://github.com/nazgul33/dist/blob/master/konlpy-0.4.4-py2.7.egg?raw=true)

## Install egg file
    $ easy_install konlpy-0.4.4-py2.7.egg

## This work was done with help of Alex Suh. ( http://chocolab.io )

- you can't attach python thread to jvm due to nature of Py4J
- you can use as many python thread you can use,
- but access to KoNLPy api in java space will be synchronized by Py4J.
- Py4J is much slower than JPype1

## from [About Py4J](https://www.py4j.org/about.html)

> In terms of performance, Py4J has a bigger overhead than both of the previous solutions because it relies on sockets, but if performance is critical to your application, accessing Java objects from Python programs might not be the best idea :-) If you have a particular use case that you want to speed up with Py4J, do not hesitate to write on the mailing list or open an issue and we’ll see what we can do.