# Mathematical Optimisation of Life-Cycle Assessment Models

## Introduction

Life-cycle assessment models consist of a network of processes and flows that describe the full life-cycle of 
an industrial process. Often one can choose how the network is constructed
in order to deliver a particular product or service. 

This project focuses on how we can minimise the environmental impact and cost
of generating a product or service using an openLCA (http://www.openlca.org) database of component
processes and flows.

The project software allows you to build a variety of optimisation models with data. It dynamically generates a graphical
user interface to configure, build and execute each model so that an end user can solve many types of task and scheduling
problems without the need to do any programming.

## Mola

The optimisation problems are solved using Python and [pyomo](http://www.pyomo.org/) in a Python package
called `mola`. 

`Mola` is a low level package that provides functionality to build a `pyomo` abstract model in a Python class called
a `Specification`. The `Specification` class is used to automatically build a user interface for
the optimisation problem. It distinguishes between data provided by a user from data supplied by a database. It
provides methods to populate the mathematical model using data in a `pyomo` DataPortal.

`Mola` also contains a set of functions that build SQL queries to interrogate openLCA databases. This makes it easier
to use openLCA data with `pyomo` to solve optimisation problems in a Jupyter notebook.

An example Jupyter notebook containing an optimisation problem is shown below. The notebook solves the problem of minimising the cost of delivering beer
from a number of breweries in the Netherlands to customers by lorry subject to resource and demand constraints. 
This example is taken from a tutorial for [AIMMS](https://download.aimms.com/aimms/download/references/AIMMS_tutorial_beginner.pdf),
which is a commercial software package for solving optimisation problems in engineering. For simplicity, this example
is self-contained: all the data is supplied by the user so there is no need to connect to a database.

![molaqt](https://github.com/paulemms/LCA/blob/master/molaqt/resources/AIMMS_Jupyter.png?raw=true)

The full Jupyter notebook is available 
[here](https://github.com/paulemms/LCA/blob/master/notebooks/AIMMS_Tutorial_Example.ipynb). It describes the
process of building a concrete model in `pyomo` and how this is transformed into an abstract model in the
 `AIMMSSpecification` class for `mola`.

## Molaqt

A QT Python application called `molaqt` allows a user to configure and solve a collection of sample
optimisation problems in a graphical user interface. The main display of the application is shown below with a
state task network optimisation problem loaded.

![molaqt](https://github.com/paulemms/LCA/blob/master/molaqt/resources/Mola.png?raw=true)

This particular example is a unit, task and scheduling problem in chemical engineering. It is a classical problem that
started the field of process system engineering (PSE). 

The optimisation problem can be represented as
a Mixed Integer Linear Programming (MILP) problem in `pyomo`. `Molaqt` dynamically builds a user interface from a 
`KondiliSpecification` class that contains an abstract `pyomo` model of a state task network. The model developer needs
to build this class and typically this is done in a Jupyter notebook using a concrete `pyomo` model.

Using the user interface in `molaqt`, an end user can build new state task networks for other reactions and solve the
resulting optimisation problems without the need to do any programming. Thus, the two packages provide a separation
between model building (`mola`) and model configuration and execution (`molaqt`).

## Life-cycle models

To build a life-cycle model, we need to break down industrial processes into their emissions or elementary flows. An
openLCA database provides this decomposition. There is too much data for a user to enter the break down manually on 
a complex network of processes and flows.

An example Jupyter notebook for minimising the environmental impact of growing and transporting oranges 
is given in the [Orange Juice Toy Problem](https://github.com/paulemms/LCA/blob/master/notebooks/Toy_Problem_C1_Orange_Juice.ipynb).
It uses the `GeneralSpecification` class which is described in the
Jupyter notebook called [LCA Specification](https://github.com/paulemms/LCA/blob/master/notebooks/General_Specification_v5.ipynb).

The abstract model is more complex than the previous examples since it deals with the breakdown of a network into elementary flows.
However, using the same process of generating an abstract `pyomo` model and embedding it in a `Specification` class,
we can generate a user interface that allows a user to configure and execute the model without writing code. 

## About

The two Python packages `mola` and `molaqt` are named after the ocean sunfish shown below.

![Mola mola](https://upload.wikimedia.org/wikipedia/commons/thumb/8/84/Sunfish2.jpg/735px-Sunfish2.jpg)

[___Mola mola: Ocean sunfish___](https://en.wikipedia.org/wiki/Ocean_sunfish)

 
 
 
