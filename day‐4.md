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
			fmt.Fprintf(w, "TENET")
		case "/RegNumber":
			fmt.Fprintf(w, "Cat")
		case "/Department":
			fmt.Fprintf(w, "Chess")
		case "/Color":
			fmt.Fprintf(w, "Black")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/hello\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}}