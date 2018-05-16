# Overview

The purpose of the toolbox is to provide dockerized infrastructure necessary for the talk, namely:

* Grafana
* Prometheus
* Alert Manager

[Docker](https://www.docker.com/) installation is required.

# Mac and Windows

This must be fairly easy. Navigate to the toolbox folder and execute:

toolbox$ docker-compose -f docker-compose.yml up

# Linux

This is not that easy due to [#264](https://github.com/docker/for-linux/issues/264).
Replace all occurrences of `host.docker.internal` with the IP of your host (wifi, ethernet interface). Then proceed as described above. This is not tested so please [report an issue](https://github.com/luchob/monitoring-poc/issues) if it does not work.