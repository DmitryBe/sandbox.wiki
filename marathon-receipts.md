> marathon group config example

```json
{
  "id": "/luigi",
  "apps": [
    {
        "id": "cohort-worker",
        "cpus": 0.2,
        "mem": 4000,
        "instances": 5,
        "cmd": "./start_worker.sh",
        "constraints": [ [ "layer", "LIKE", "persistent" ] ],
        "container": {
            "docker": {
                "forcePullImage": true,
                "image": "docker-dev.hli.io/ccm/hli-luigi-extend-spark:0.0.1",
                "network": "HOST",
                "parameters": [
                    {
                        "key": "env",
                        "value": "RABBIT_RABBITMQ_URL=amqp://qs:password@10.1.39.184:5672/"
                    },
                    {
                        "key": "env",
                        "value": "RABBIT_QUEUE=cohort_luigi"
                    }
                ],
                "privileged": false
            },
            "type": "DOCKER"
        },
        "labels": {
            "appname": "luigi_worker",
            "traefik.enable": "false"
        },
        "uris": [
            "http://marathon.prod-ccm-v2.hli.io/v2/artifacts/hive-site.xml",
            "http://marathon.prod-ccm-v2.hli.io/v2/artifacts/luigi.cfg"
        ]
    }
  ]
}
```