FROM ubuntu:latest
RUN apt update && apt install -y curl
CMD ["bash" , "-c", "while true; do curl http:/web; sleep 5; done"]
