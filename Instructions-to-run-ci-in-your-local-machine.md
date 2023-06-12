On a terminal in your local machine

- Clone the base repository: 

  `git clone https://github.com/iansmith/parigot.git`
  
- Go to the parigot code directory as our root:

  `cd parigot`
  
 - Start Docker daemon:
 
    **On linux:**
      `sudo service docker start`
      
    **On Windows and macOS:**
      Open the Docker Desktop Application
    
    To ensure the docker is running properly, run the command; if it is running, it should give a list of all containers.:

      `docker ps`
      
 - To run the dagger ci:

    `go run ci/main.go`

    
 **If everything is working properly, the following will be displayed in the log:**
 
 `Building with Dagger`

## Note:

The current version takes much time to download the package from the Internet and build the image :(
