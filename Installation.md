Download and install Go from [go.dev](https://go.dev), then enter the following command in your terminal:
```sh
go install github.com/mandriota/what-anime-tui@latest
```

You may also need to add `go/bin` directory to `PATH` environment variable.
Enter the following command in your terminal to find `go/bin` directory:
```sh
echo `go env GOPATH`/bin
```

# Bash Installation
```sh
echo "export PATH=$(echo `go env GOPATH`/bin):$PATH" >> ~/.bashrc
```
(If you are using zsh or any other bash compatible shell with support of initialisation file, just replace `~/.bashrc` with it)