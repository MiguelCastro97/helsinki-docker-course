#Small image to use
FROM alpine:3.21

#The work directory to use
WORKDIR /usr/src/app

#Copy the hello.sh into the working directory
COPY hello.sh .

#Add execution permission
RUN touch additional.txt

#When running docker run the command will be ./hello.sh
CMD ["./hello.sh"]