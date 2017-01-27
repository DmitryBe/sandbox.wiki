### marathon group config example
```json
{
  "id": "/group_name",
  "apps": [
    {
        "id": "app-name",
        "cpus": 0.2,
        "mem": 1000,
        "instances": 1,
        "cmd": "./start_something.sh",
        "constraints": [ [ "layer", "LIKE", "mesos_layer_name" ] ],
        "container": {
            "docker": {
                "forcePullImage": true,
                "image": "docker_image_path:0.0.1",
                "network": "HOST",
                "parameters": [
                    {
                        "key": "env",
                        "value": "KEY=amqp://user:password@10.1.39.184:5672/"
                    }
                ],
                "privileged": false
            },
            "type": "DOCKER"
        },
        "labels": {
            "appname": "app_worker",
            "traefik.enable": "false"
        },
        "uris": [
            "http://marathon.prod-ccm-v2.hli.io/v2/artifacts/artefact_name.xml"
        ]
    }
  ]
}
```
> artefact can be found inside running container by path /artefacts/*.*

### upload app config
`curl -include -XPUT "$MARATHON_MASTER/v2/groups?force=true" -d @$1`

### upload artefact (file) to marathon (marathon_artefact_upload.sh)
```bash
#!/bin/bash

# Upload artifacts to marathon
MARATHON_MASTER="http://marathon.prod-ccm-v2.hli.io"

curl -include -XPOST "$MARATHON_MASTER/v2/artifacts" --form file=@$1
```

### download manually
`curl -s http://marathon.prod-ccm-v2.hli.io/v2/artifacts/artefact_name.xml -s artefact_name.xml`