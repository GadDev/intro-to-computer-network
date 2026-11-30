---
layout: "../../../layouts/StudyGuideLayout.astro"
title: "Your first Go program"
description: "Compile a program, add a library, and keep its dependencies in a Go module."
collection: "first-program"
nextPath: "tutorials/first-program/rust/"
nextLabel: "Try Rust next"
---

## Install Go and run a program

Install Go from its official guide, open a new terminal, and run `go version`. Create a fresh folder named `first-go` and enter it in your terminal. Create a module with `go mod init example.com/first-go`. Save this as `main.go`.

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, networks!")
}
```

Run `go run .`. Go compiles and runs the program. Run `go build -o hello .` to keep a native executable, then `./hello`. On Windows, use `go build -o hello.exe .` followed by `.\hello.exe`.

To add a third-party module, run `go get rsc.io/quote` and make this the contents of `main.go`.

```go
package main

import (
    "fmt"

    "rsc.io/quote"
)

func main() {
    fmt.Println("Hello, networks!")
    fmt.Println(quote.Go())
}
```

Run `go mod tidy` and `go run .`. Expect the greeting and the library’s Go quote. `go.mod` records the module and its dependencies. `go.sum` records checksums used to verify downloaded module files. Each project has its own module file and can share a download cache with other projects. Go projects normally use modules without creating a Python-style virtual environment. If Go says it cannot find `go.mod`, check the current directory.

[Install Go](https://go.dev/doc/install) · [Get started with Go](https://go.dev/doc/tutorial/getting-started) · [Go modules reference](https://go.dev/ref/mod)

**Check your work.** Open a new terminal, return to the module folder, and run it again. Explain what the executable contains and where the module records its dependency.
