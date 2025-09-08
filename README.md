Programatically creating new releases in RunPod for serverless endpoints relying on a Docker registry.

You have a RunPod endpoint not tied to a docker image instead of being connected to a Github repository? Then this is for you.

A nice side-effect of using this workflow is that it's much cheaper running your build on Github Actions than in RunPod.

```yaml

jobs:
  build-and-push:
      ...

  deploy:
    needs: build-and-push
    uses: halbgut/runpod-serverless-deploy/.github/workflows/deploy-runpod.yml@v1
    with:
      image_name: IMAGE_NAME
      endpoint_id: "ENDPOINT_ID"
    secrets: inherit
```

See [blog post](https://lucaschmid.net/blog/runpod-deploy) for more examples.
