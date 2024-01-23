Tasks done:
* Install docker
* launch container using base docker image at: https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
* command to launch container using Windows PowerShell: <code>docker run -e PASSWORD=changeit  -v "${PWD}":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024</code>
* login id: rstudio, password: whatever specified in the command
