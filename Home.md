# What is Project AGI?

Project AGI is a research programme for Artificial General Intelligence. We are investigating methods in the machine learning, neuroscience and artificial intelligence literature that we believe will help us understand how general intelligence works.

See our blog, [http://blog.agi.io](http://blog.agi.io) and our [website](http://agi.io).

# Source Code

We have written a lot of research-quality software, which we are happy to share. Note that our current objective is research, not product: This is not software you can plug and play. There are no guarantees that it will work. By definition, since we are still working on it, it does not work yet.

We often reproduce algorithms and results from academic papers. Implementations of these algorithms are included in our code. In general, we do not use third-party libraries (such as TensorFlow or Caffe) for these algorithms. This is simply because we want to fully test our understanding and the completeness of publications. Don't expect our implementations to be faster or more robust than bulletproof libraries of production quality code!

Thanks to all the academics who have helped us reproduce their algorithms in our code. Your help is very much appreciated, and this helps to ensure that academic research is reproducible.

## Software Architecture

Our software has an algorithmic component, which is currently mostly Java. We also have a framework layer, in Python, which we use to automate and systematize experiments. 

The sofware is written to facilitate research, with emphasis on:

* Reproducibility of results, by capturing all parameters and inputs

* Easy debugging of algorithms, by retrospectively being able to build graphical interfaces to explore data

* Fast development of new algorithm variants, and fast understanding of their limitations

The idea is that the Python framework is compatible with other machine learning libraries, and the Java stuff is an internal component. In total we can easily compare existing results with our own methods. 

## Java stuff (/code/core)

The Java code (package io.agi) is divided into 2 sub-packages: 

* core: This package contains algorithm implementations

* framework: This package contains code to execute algorithms in a systematic and reproducible way as a distributed graph of processing nodes

## HTML interface (/code/www)

We also provide a basic HTML user interface to facilitate exploring and understanding the Java code, particular via the experimental framework classes.

