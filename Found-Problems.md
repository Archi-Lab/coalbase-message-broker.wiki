## Confluent does not support docker swarm
Source: ["Right now, Confluent does not plan to officially support swarm in our Docker images. "](https://github.com/confluentinc/cp-docker-images/issues/213)
This results in problems for deployment:
* *network_mode* is not supported in docker swarm

