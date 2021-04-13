# Mathematical Optimisation of Life-Cycle Assessment Models

## Introduction

Life-cycle assessment models consist of a network of processes and flows that describe the full life-cycle of 
an industrial process. Often one can choose how the network is constructed
in order to deliver a particular product or service. 

This project focuses on how we can minimise the environmental impact and cost
of generating a product or service using an openLCA (http://www.openlca.org) database of component
processes and flows.

A QT Python application called `molaqt` allows a user to configure and optimise a collection of sample
optimisation problems. The main display of the application is shown below with a state task network optimisation
problem loaded.

![molaqt](https://github.com/paulemms/LCA/blob/master/molaqt/resources/Mola.png?raw=true)

This particular example is a unit, task and scheduling problem in chemical engineering and 
can be represented as a Mixed Integer Linear Programming (MILP) problem.

The optimisation problem is solved using Python and
[pyomo](http://www.pyomo.org/) in an underlying Python packaged called `mola`. 
The Python package is named after the ocean sunfish shown below.

![Mola mola](https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/Sunfish2.jpg/735px-Sunfish2.jpg)

[___Mola mola: Ocean sunfish___](https://en.wikipedia.org/wiki/Ocean_sunfish)

 
 
 
