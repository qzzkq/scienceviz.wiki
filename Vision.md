# Name: Distributed Modeling of the Cosmic Web

## Introduction

On the largest scales, the Universe looks like a kind of foam: matter forms long filaments and dense clusters, separated by huge empty regions called voids. This structure, known as the *cosmic web*, developed from the almost uniform early Universe under the influence of gravity and the expansion of space.

This process cannot be described analytically, so scientists study it using numerical simulations. Our project is a simulator that reproduces this development. It starts with a cube of almost uniform matter, hundreds of megaparsecs in size, calculates its evolution over billions of years, and shows how the cosmic web forms.

## Relevance

Last year, our team developed an N-body simulator. It worked well for planetary systems and galaxies, but the calculations took a long time. Our final simulation, for example, took around 10 hours to complete.

The next logical step would be to parallelize our algorithm across several computing devices and improve the video engine. However, scaling the simulator to a computing cluster does not offer the level of scientific and technical challenge expected from a year-long project.

Therefore, we decided to look at a much larger scale and chose the Universe as the object of our simulation.

Simulating the Universe with sufficient resolution requires more memory and computing time than a single computer can provide. This makes the task ideal for distributed computing.

Existing scientific software packages solve this problem, but they are often very complex, and their distribution mechanisms are hidden inside ready-made frameworks. We propose a compact and transparent simulator in which we implement the logic of space partitioning and data exchange between computers ourselves. This will make it possible to study each step of the process in detail.

As a result, the project will combine a real physics problem with the study of distributed computing, computer networking, and the analysis of the time spent on different stages of calculations.

## Goal

Our goal is to develop a distributed simulator of the large-scale structure of the Universe in C++.

Matter will be represented as a gas on a three-dimensional grid. Its density will change across neighboring cells under the influence of gravity, using a coordinate system that expands together with the Universe.

The cube will be divided between several computers. At each simulation step, they will exchange boundary layers of cells. Initially, all calculations will run on central processing units (CPUs). Later, if possible, we will also move some of the calculations to graphics processing units (GPUs).

The main focus will be on the distributed computing system itself. We will measure how much faster the simulation becomes as more computers are added. We will also compare the time spent on calculations with the time required to exchange data over the network.

The results will be visualized offline as a video showing the cube and the processes taking place inside it from different viewpoints. Finally, we will compare the simulated filaments and voids with those produced by established scientific simulations to check whether our physical model is correct.