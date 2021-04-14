## Dockerfile 
1. If our Dockerfile contains the compile or build steps to create the application executables for execution, those source code artifacts used to create the executable need not be there in a production images. The production image just requires application executable not your source code, for this we can use _**multistage Dockerfile**_ which reduces the image size too. Our moto is to create a production ready image with the runtime and the executables alone.
## Compose Files
2. Removing any local bind mounts, so that code stays inside the container and can’t be changed from outside and use volumes to store persistent data.
3. Binding to different ports on the host.
4. Setting environment variables differently, such as reducing the verbosity of logging, or to specify settings for external services such as an email server
5. Specifying a restart policy like restart: always to avoid downtime
6. Adding extra services such as a log aggregator
