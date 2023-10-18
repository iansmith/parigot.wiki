First thing to do is fork the repo to yourself.  You'll have your own copy, you can create branches and such on your copy without any issues.

Once you have a cloned copy locally, then you should go to the root of the repo and `cat .devcontainer/devcontainer.json` to see what you have in yours.  Then replace the whole file with this:

```json
{
	//"build": { "dockerfile": "Dockerfile" },
	"image": "iansmith/parigot-base:0.4",
	"customizations": {
	  "vscode": {
		"features":{
			"docker-in-docker":"latest"
		},
		"extensions": [
			"golang.go",
			"ms-vscode.makefile-tools",
			"stkb.rewrap",
			"ms-vscode-remote.remote-containers"
		]
	  }
	},
	//"mounts":["source=/var/run/docker.sock,target=/var/run/docker-host.sock,type=bind"],
	"runArgs": ["-v", "/var/run/docker.sock:/var/run/docker.sock","--add-host=host.docker.internal:host-gateway"]
  }
```

The above uses the pre-built docker container on the web.  Then when you are at the top of the repo, you should be
able to do `code parigot.code-workspace`.  When the VSCode window comes up, you should in the bottom right something that says "this project has a dev container, do you want to open it inside the dev container" and you should say yes.

Once it does some one-time initialization of the container and image, it should give you a prompt.  You can do `cat /etc/os-release` and that file should have information like this:
```shell
NAME="Alpine Linux"
ID=alpine
VERSION_ID=3.19_alpha20230901
PRETTY_NAME="Alpine Linux edge"
HOME_URL="https://alpinelinux.org/"
BUG_REPORT_URL="https://gitlab.alpinelinux.org/alpine/aports/-/issues"
```

I'm going to link to some key files for this effort. I'm going to link to the "main" repo and I'm sure you can translate that to the repo on your local disk.

[Two files that make up the go portion of the generated code](https://github.com/iansmith/parigot/tree/master/command/protoc-gen-parigot/template/go)

I'm sorry if those files are a bit convoluted.  If you look you'll usually see that there is some prologue and then some type of iteration is done, first walking all the services in the proto file and the walking all the methods on that interface.


