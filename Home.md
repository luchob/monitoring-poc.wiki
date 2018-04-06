# Welcome to the monitoring POC (proof-of-concept) wikw

## What is this?

This is a small project which is the foundation for my lecture for the [jPrime](https://jprime.io) conference in Sofia, May 2018. In consists of the following parts.

* _demo-service_ - a small Spring Boot 2 application which exposes few metrics which can be later queried and visualised.
* _quotes-service_ and _quotes-dashboard_ - a more realistic application containing of a backend service which stores clever quotes and a small angular app that is able to expose these with REST API.
* toolbox - dockerized components which will help the learner to quickly set everything up and running.

## How to start?

Basically a nice start will be to visit the lecture in Sofia Tech part or watch it online (if possible). The next step is to get everything up and running and experiment with prometheus and grafana by yourself. Each component is described in a separate chapter in this wiki. I recommend to get started with the toolbox.

