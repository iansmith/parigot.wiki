# Start
## Containers

### Hard
1. make devcontainer work via alpine+musl
  - will probably building many software packages from source

### Med
  
1. make the .devcontainer/Dockerfile build correctly outside of vscode
  * build for multiple platforms with the buildx magic
  * upload to docker hub (svc account)
  * configure vscode to use the pre-built container
  * write up a document and put on site
    * Explain both options (build yourself or use our container)
 
2. Confirm we can run our binaries in a “docker container” that is minimal
 * Check the docker support for WASM
 * Check the OCI support for containerd
   * Does OCI support wasm?  Did docker add it?
     * Confirm our code works on gvisor

## Go

### Med
1. learn dagger...
  * Go programming is how you build your CI/CD pipelines
2 Fix the older sys calls to work correctly in terms of the way they return errors
  * Everything should have an error code, not strings
  * lib.Run() should do the check for error and convert to a go error


### Easy
1 Work through tutorial
2 Make logging work through the “normal” context mechanism
  * Remove all refs to Pctx in source code and generators


## Miscellaneous

### Med
* 