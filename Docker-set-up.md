Tasks done:
* Install docker
* launch container using base docker image at: https://hub.docker.com/repository/docker/risserlin/bcb420-base-image
* command to launch container: docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024
* Since I ran it on windows powershell, have to change "$(pwd)" to "%cd%", or else get error about invalid characters
* login id: rstudio, password: whatever specified in the command
