# linkedlist

<p align="center">
<img alt="linkedlist: a generic linked list in Go. Four pandas walk in a line, each holding the rope of the next, and each carries a crate." src=".github/assets/banner.webp" width="100%">
</p>

[![ci](https://img.shields.io/github/actions/workflow/status/1995parham/linkedlist/ci.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=ci)](https://github.com/1995parham/linkedlist/actions/workflows/ci.yaml)
[![Go version](https://img.shields.io/github/go-mod/go-version/1995parham/linkedlist?style=flat-square&logo=go&logoColor=white&color=00ADD8)](go.mod)
[![coverage](https://img.shields.io/codecov/c/github/1995parham/linkedlist?style=flat-square&logo=codecov&logoColor=white)](https://codecov.io/gh/1995parham/linkedlist)
[![Go reference](https://img.shields.io/badge/go-reference-FFC53D?style=flat-square&logo=go&logoColor=white)](https://pkg.go.dev/github.com/1995parham/linkedlist/pkg/list)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-F0527A?style=flat-square)](LICENSE)

A small linked list in Go that works with any type. I wrote it before Go 1.18, when generics were still a promise, and it has followed the language since: each new generic feature finds a place here.

- 🧬 **Any type, checked by the compiler.** `list.New[int]()` holds integers and nothing else. There is no `any` and no cast.
- 🔁 **Works with `range`.** `Values`, `All`, `Filter` and `Map` are iterators, so they fit `for` loops and the `slices` package.
- 🪄 **Generic methods.** `Map` turns a list of one type into values of another, which needs Go 1.27.
- 📊 **A sorted list too.** `list.NewSorted` keeps its elements in order as you insert them.

## Quick start

You need Go 1.27 or later.

```bash
go get github.com/1995parham/linkedlist
```

```go
package main

import (
	"fmt"
	"slices"

	"github.com/1995parham/linkedlist/pkg/list"
)

func main() {
	l := list.New[int]()

	l.PushFront(20)
	l.PushFront(10)
	l.PushBack(42)

	fmt.Println(l) // [ 10 20 42 ]

	round := l.Filter(func(i int) bool { return i%10 == 0 })
	fmt.Println(slices.Collect(round)) // [10 20]

	labels := l.Map(func(i int) string { return fmt.Sprintf("#%d", i) })
	fmt.Println(slices.Collect(labels)) // [#10 #20 #42]
}
```

This is that list in memory. Each element knows only the next one:

```mermaid
flowchart LR
  head(["Head"]) --> a["10"] --> b["20"] --> c["42"] --> e(("end"))
  classDef head fill:#FFC53D,stroke:#8A5A00,color:#0C2D48
  classDef node fill:#00ADD8,stroke:#075E75,color:#06262C
  classDef last fill:#F0527A,stroke:#8E1F41,color:#fff
  class head head
  class a,b,c node
  class e last
```

## What it can do

| Method | What it does | Cost |
| --- | --- | --- |
| `PushFront(v)` | adds an element at the front | O(1) |
| `PushBack(v)` | adds an element at the end, after a walk to it | O(n) |
| `Len()` | counts the elements | O(n) |
| `Values()` | an iterator over the values | O(n) |
| `All()` | an iterator over each index and value | O(n) |
| `Filter(fn)` | an iterator over the values that `fn` accepts | O(n) |
| `Map(fn)` | an iterator over the results of `fn`, of any type | O(n) |
| `Collect()` | a slice of all the values | O(n) |

The iterators are lazy: they walk the list only as far as you read.

## A sorted list

A type that can compare itself with another of its kind goes into a sorted list:

```go
type Score int

func (a Score) Less(b Score) bool { return a < b }

scores := list.NewSorted[Score]()
scores.Insert(30)
scores.Insert(10)
scores.Insert(20)

fmt.Println(scores) // [ 10 20 30 ]
```

## How it followed Go

| Go | What the language got | Where it is used here |
| --- | --- | --- |
| 1.18 | type parameters | `List[T]` |
| 1.23 | functions you can `range` over | `Values`, `All`, `Filter` |
| 1.26 | constraints that refer to themselves | `Comparable[C Comparable[C]]`, for the sorted list |
| 1.27 | methods with type parameters of their own ([#49085](https://github.com/golang/go/issues/49085)) | `Map[U any]` |

Before Go 1.27, `Map` had to be a function beside the type, because a method could use only the type parameters of its receiver. Now it is a method like the others:

```go
func (l *List[T]) Map[U any](fn func(T) U) iter.Seq[U]
```

[`main.go`](main.go) is a tour of everything above; `go run .` shows it.

## License

[GPL-3.0](LICENSE). The illustration in the banner was made with an image model.
