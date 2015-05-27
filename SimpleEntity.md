## Modelling Simple Entity

Before starting to play with the basics of Morpheus, we have to install the Morpheus Scala compiler plugin. The instructions can be found [here](https://github.com/zslajchrt/morpheus/wiki/IDE_Setup). This plugin generates so called fragment classes for all fragments in found the project.

We can run this tutorial in REPL or as standalone programs that can be found in [the tutorial repository](https://github.com/zslajchrt/morpheus-tutor).

This tutorial is conceived as a step-by-step development of an imaginary chat application, in which each step reveals a new Morpheus feature.

Before delving into this tutorial, however, I definetly recommend going through the README.md file, which gives a brief overview of the basic Morpheus concepts.

```scala
@fragment
trait Contact {
   var firstName: String = _
   var lastName: String = _
   var male: Boolean = _
   var nationality: Locale = _
}
```

```scala
val contact = singleton[Contact].!
```

```scala
val contact = singleton[Contact].~
```

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA

println(s"${contact.firstName} ${contact.lastName} ${contact.nationality} ${contact.male}")
```