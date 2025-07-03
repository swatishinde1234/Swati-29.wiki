name: Super-Linter

on: push

permissions: # Explicit permissions (recommended by Checkov)
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v2

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}




name: Super-Linter

on: push

permissions:
  contents: read

jobs:
  super-lint:
    name: Lint code base
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Run Super-Linter
        uses: github/super-linter@v6
        env:
          DEFAULT_BRANCH: main
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          VALIDATE_ALL_CODEBASE: true




<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Welcome</title>
  </head>
  <body>
    <h1>Welcome</h1>
  </body>
</html>





docker container run -d --name nginx-1 -p 80:80 nginx docker container ls
docker swarm init --advertise-addr=192.168.0.13

docker swarm join --token
SWMTKN-1-621hdy7u66x8ls8nnvq45ce7hv665sdntyr5mhv6apsw7tb2tt-626eznw64lrg04hr67cgoqjk0 192.168.0.13:2377

ssh-keygen




main.go(vs.code)
import (### 
	"fmt"
	"log"
	"net/http"
)
func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/hello":
			fmt.Fprintf(w, "Hello, World!")
		case "/name":
			fmt.Fprintf(w, "Swaa")
		case "/RegNumber":
			fmt.Fprintf(w, "29")
		case "/Department":
			fmt.Fprintf(w, "BCA")
		case "/Color":
			fmt.Fprintf(w, "Pink")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}}





type in docker 
1)docker pull nginx 
2)docker run -idt nginx
 3)docker ps
4)docker build. -t Docker_Username/filename
5)Rename the current Docker file as Dockerfile-old
6)Create a New docker file as Dockerfile
Paste the Following code in the Dockefile which you've Created

FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10

# Set the working directory to the root directory path
WORKDIR /

# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]





/var/www/html(commands for docker, directory)
1.cd/var/www/html
2.Add an index.html file in this directory
3.ls
4.systemctl start apache2
5.ifconfig
6.systemctl status apache2
7.systemctl stop apache2
8.service apache2 start
9.service apache2 status
10.service apache2 stop






# The top-level directory is the root filesystem and contains all of the files required to boot the operating system before other filesystems are mounted as well as the files required to boot the other filesystems. After boot, all of the other filesystem are mounted at standard mount points as subdirectories of the root.
 
/bin: Contains essential command binaries.
/boot: consists of the static bootloader, kernel executable, and files required to boot the Linux OS.
/dev: Contains device files to facilitate access to every hardware device attached the system.
/etc: Local system configuration files. Configuration files for installed application may be saved here as well.
/home: Each user on the system has a subdirectory here for storage.
/lib: Shared library files that are required for system boot.
/mnt: Temporary mount point for regular filesystems.
/opt: Optional files such as third-party tools can be saved here.
/root: The home directory for the root user.
/sbin: This directory contains executables used for system administration (binary system files).
/tmp: The operating system and many programs use this directory to store temporary files. This directory is generally cleared upon system boot and may be deleted at other times without any warning. 













