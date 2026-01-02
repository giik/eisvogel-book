---
book: true
top-level-division: chapter
toc: true
toc-depth: 3
articleclass: book

# defaults to false
toc-own-page: true

# avoid page break inside listings (defaults to false)
listings-no-page-break: true
listings-no-prefix: true
number-sections: true
metadata:
  chapters: true

# disables line numbers for all listings (defaults to false)
listings-disable-line-numbers: true

code-block-font-size: \scriptsize

---

# **Introduction**

Pandoc provides an interface for users to write programs (known as
filters) which act on pandoc’s AST.

# **Chapter 1: The Basics**

Here, we introduce the basic concepts of critical thinking and programming.

```{.swift #lst:foo caption="This is listing foo."}
class Foo: StaticFooProtocol {
  func render(e: any Encoder, index: Int) {
    // ...
  }
}
```

# **Chapter 2: The Software Bridge**

Let's examine this other code.

```{.swift #lst:bar caption="This is listing bar (and not foo)."}
struct Renderer: View {
  // ...
}
```
The function of the oven is described by the following equation:

$$ x = \frac{1}{2} $$ {#eq:label}

# **Chapter 3: The Geometry of Spacetime**

There is a very complex equation at play here.

$$ x = \frac{1}{2} $$ {#eq:label-2}
