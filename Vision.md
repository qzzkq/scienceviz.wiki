# Name: Distributed Modeling of the Cosmic Web

## Introduction

On the largest scales, the Universe looks like a kind of foam: matter forms long filaments and dense clusters, separated by huge empty regions called voids. This structure, known as the *cosmic web*, developed from the almost uniform early Universe under the influence of gravity and the expansion of space.

This process cannot be described analytically, so scientists study it using numerical simulations. Our project is a simulator that reproduces this development. It starts with a cube of almost uniform matter, hundreds of megaparsecs in size, calculates its evolution over billions of years, and shows how the cosmic web forms.

## Relevance

Last year, our team developed an N-body simulator. It worked well for planetary systems and galaxies, but the calculations took a long time. Our final simulation, for example, took around 10 hours to complete.

The next logical step would be to parallelize our algorithm across several computing devices and improve the video engine. However, we felt that simply scaling the existing project to a computing cluster would not provide enough scientific and technical challenge for a year-long project. So we decided to think on a larger scale and chose the Universe as the subject of our new simulation.

For this project, we will need to develop a completely new engine, since the physical processes involved in the formation of large-scale structures are different. At the same time, simulating the Universe with sufficient resolution requires much more memory and computing time than a single computer can provide. This makes distributed computing a natural part of the project.

The scale of the problem also gives us enough room to explore the technical side of the project over the whole year: we will need to develop the new simulation engine, divide the computational space between several machines, and implement data exchange between them.

Existing scientific software packages already solve these problems, but they are often very complex, and their distribution mechanisms are hidden inside ready-made frameworks. We propose a compact and transparent simulator in which we implement the logic of space partitioning and data exchange between computers ourselves. This will allow us to study each part of the system in detail.

As a result, the project will combine a real physics problem with the study of distributed computing, computer networking, and the analysis of the time spent on different stages of the calculations.
## Goal

Our goal is to develop a distributed simulator of the large-scale structure of the Universe in C++.

Matter will be represented as a gas on a three-dimensional grid. Its density will change across neighboring cells under the influence of gravity, using a coordinate system that expands together with the Universe.

The cube will be divided between several computers. At each simulation step, they will exchange boundary layers of cells. Initially, all calculations will run on central processing units (CPUs). Later, if possible, we will also move some of the calculations to graphics processing units (GPUs).

The main focus will be on the distributed computing system itself. We will measure how much faster the simulation becomes as more computers are added. We will also compare the time spent on calculations with the time required to exchange data over the network.

The results will be visualized offline as a video showing the cube and the processes taking place inside it from different viewpoints. Finally, we will compare the simulated filaments and voids with those produced by established scientific simulations to check whether our physical model is correct.