This repository contains the publicly available scenarios of The Power of Darkness interactive adventure engine.

The gamebooks found here are ported for testing purposes and all copyrights go to their respective owners.

To try out the scenarios, you need to run the game engine. You can do this quickly by running the below command from within the pod-scenarios folder:

```bash
docker-compose up
```

The command requires [docker and docker compose](https://docs.docker.com/compose/).

## Checking the scenarios

Every pull request is checked for broken links, missing images, markup that doesn't parse and mistakes in scripts. To run the same check yourself, run this command from within the pod-scenarios folder:

```bash
docker run --rm --pull always --platform linux/amd64 -v "$PWD:/scenarios:ro" mepemotrarial/pod-server:latest src/cli/pod.js validate /scenarios
```

Errors make the check fail. Warnings don't.
