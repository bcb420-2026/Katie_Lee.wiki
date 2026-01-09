## Objectives
* Create own Docker image from [bcb420-base-image](https://hub.docker.com/r/risserlin/bcb420-base-image)
* Add libraries to the image: DESeq2, pheatmap, enrichplot
* Create a container with Docker image
* Write scripts in RNotebook with Docker image
***

## 3.1 Dockerfile Terms
* Dockerfile: a description of everything needed for the image (commands)
* Commands:
    * FROM - which operatiing system to start from. What is your base.
    * RUN - execute a given command
    * COPY - copy local files into the new container
    * CMD - to specify default parameters for the container
    * ENTRYPOINT - specify scripts to be run at image creation

## 3.2 Creating Docker Image