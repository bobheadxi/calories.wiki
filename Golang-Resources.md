## External Resources
- [Getting Started Documentation](https://golang.org/doc/code.html)
- :fire: [Effective Go](https://golang.org/doc/effective_go.html) - this one is good
- [Go cheatsheet](http://www.newthinktank.com/2015/02/go-programming-tutorial/)
- :fire: [Go and Postgres](https://github.com/lib/pq) - this is a good idea
- [Go Package Manager](https://github.com/Masterminds/glide)
- [Go and Heroku](https://github.com/heroku/go-getting-started)

Examples:
- :fire: [Facebook Messenger interactions in Go](https://github.com/abhinavdahiya/go-messenger-bot/blob/master/messenger.go) - we won't use this wrapper, but use it to guide building our own stuff (another one [here](https://github.com/kkdai/FBBotTemplate))
- [Go Slack Bot](https://github.com/ubclaunchpad/rocket)

Other stuff:
- :fire: [Manually setting up Heroku tables](https://stackoverflow.com/questions/20775490/how-to-create-or-manage-heroku-postgres-database-instance)

## Rob's Go Notes
### Features

Standard libraries: http, json functionalities, etc

Goroutines: concurrency, eg each incoming request is handled by a separate Goroutine (`handlers`?)

Crossplatform: flexible compilation, fast compilation, no VM

Tools: `go fmt` to format, `go test` to run tests, `go doc` to generate HTML documentation from code comments

## Basic Overview

### Setup

Each file starts with a `package` delcaration, which indicates a file (or group of files)

```go
package main   // making the package main indicates it is an
               // executable program when compiled
import ( ... ) // packages
const ( ... )  // constant variables
```

A file with `package main` should have a `main()` function that is called when the program is run. 

### Variables

```go
var myString string // delcaration
myString = "Hi!" // assignment
myAutoString := "Hello!" // declaration and assignment
```

### Functions

A typical function signature:

```go
func functionName(varname Vartype) returntype { ... }
```

Scope is denoted by whether the first letter of the function is capitalized or not.

```go
func CheckSession() (bool, error) { ... } // exported
func validate() (bool, error) { ... } // unexported
```

And unexported function is essentially private.

You can signify that a function is part of a class by writing:

```go
func (c *MyClass) myFunction() { ... }
```

**Errors** are handled by returning an `error` type and checking for it:

```go
_, err := validate()
if err != nil { ... }
```

### Structs

```go
type User struct { 
  Name Type
}
type Admin struct {
  User User // Admin will have access to User fields
  // other fields
}
```

Structs can also have a third column - an `annotation` - that allows you to pass extra data about the field, for example:

```go
type Post struct {
  Id    int64  `json:"id"` // this int, when encoded as JSON,
                           // will be given the key "id"
  Title string `json:"title"`
}
```



### Interfaces

Go's polymorphism alternative

- TODO not really sure how this works

```go
type Adder interface {
  // put list of functions signatures here
  Add(int) int // takes an int, returns an int
}

type MyInt struct {
  value int
}

func (myInt MyInt) Add(i int) { ... } // implement Add
```

### Concurrency
**Goroutines**
```go
func asyncTask() { ... }
func main() {
  for i:=0; i<5; i++ {
    go asyncTask()
  }
}
```

Use when you have a task (eg `asyncTask` ) where you don't care how long it takes, and all goroutines will run independently and concurrently.

If the caller exits before your goroutine finishes, however, the goroutine will be killed. RIP.

**Channels**
Channels allow goroutines to interact with each other. Useful for keeping things in sync (?)

```go
myChannel := make(chan int) // channel for transferring int
myChannel <- 1 // send data to channel
i = <-myChannel // receive data from channel
```

### Reflection
See [Wikipedia article on reflection](https://en.wikipedia.org/wiki/Reflection_(computer_programming)#Uses):
> Reflection can be used for observing and modifying program execution at runtime (...) Reflection is often used as part of software testing, such as for the runtime creation/instantiation of mock objects.

Example:
```go
import "reflect"

// Without reflection
f := Foo{}
f.Hello()

// With reflection
fT := reflect.TypeOf(Foo{})
fV := reflect.New(fT)

m := fV.MethodByName("Hello")
if m.IsValid() {
    m.Call(nil)
}
```