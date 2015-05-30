## Morphing Strategies

This lesson deals with *morphing strategies*. A morphing strategy is a key concept in Morpheus, which determines the composition of morphs. In the following paragraphs we will see how to create and use morphing strategies to control a morph's shape.

Let's begin with the two-dimensional morph that we used in the previous lesson:

```scala
val contactKernel = singleton[Contact
   with (ContactRawPrinter or ContactPrettyPrinter)
   with (StandardOutputChannel or MemoryOutputChannel)]
var contact = contactKernel.!

contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA
```

The morph model consists of four alternatives, which are sorted in the following order:

1. `Contact with ContactRawPrinter with StandardOutputChannel`
2. `Contact with ContactPrettyPrinter with StandardOutputChannel`
3. `Contact with ContactRawPrinter with MemoryOutputChannel`
4. `Contact with ContactPrettyPrinter with MemoryOutputChannel`

The ordering is determined by the structure of the morph model tree. This tree consists of three types of nodes: fragments (leaves), disjunctors (`or`) and conjunctors (`with`). The tree of our model has the following structure:

, which is evaluated from left to right.

We already know that every morph implements the reflecting trait `org.morpheus.MorphMirror`.

```scala
var altNum: Int = 0
val morphStrategy = promote[contactKernel.Model](altNum)
```

```scala
println(s"There is ${morphStrategy.altsCount} alternatives")
```

```scala
contact = contact.remorph(morphStrategy)
contact.printContact()
```

```scala
altNum = 1
contact = contact.remorph
contact.printContact()
```

```scala
var printerCoord: Int = 0
var channelCoord: Int = 0
val morphStrategy1 = promote[ContactRawPrinter or ContactPrettyPrinter](RootStrategy[contactKernel.Model](), printerCoord)
val morphStrategy2 = promote[StandardOutputChannel or MemoryOutputChannel](morphStrategy1, channelCoord)
```

```scala
contact = contact.remorph(morphStrategy2)
contact.printContact()
```

```scala
printerCoord = 1
channelCoord = 1
contact = contact.remorph
contact.printContact()
```