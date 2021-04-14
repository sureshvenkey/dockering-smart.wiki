1. If your application generates application executables by compiling or building the source codes, during the Dockerfile image creation, these application artifacts need not be there in a production images. The production image just requires application executable not your source code, for this we can use multistage Dockerfile which reduces the image size.
2. 
