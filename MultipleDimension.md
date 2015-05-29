## Multiple Dimensions

#### Motivation

In the previous lesson we abstracted the contact printer by introducing the `ContactPrinter` dimension trait. There were also two implementations of this dimension, but more could have been created, of course. The modelled system - the contact with printing capabilities - became a one-dimensional system having cardinality 2. While it may be vital to keep thinking in terms of dimensions when designing more complex systems, in traditional programming languages, including Scala, adding more dimensions to the system makes it difficult to maintain and control. Moreover, statically typed languages cannot cope with the so-called *combinatorial explosion* resulting from the fact that all combinations of fragments from all dimensions must be type-checked in compile time, what requires that all combinations must be declared manually one by one in the code, whereas the number of such combinations grows exponentially with the number of dimensions.

In this tutorial we will see how Morpheus embraces a multidimensional design and how tackles with the limitation described above.


#### Adding more dimensions

Let's refactor the current chat application. We should separate the printing style from the output device used to print the contact. This output device can be abstracted by the following dimension.

```scala
@dimension
trait OutputChannel {
  def printText(text: String): Unit
}
```

There will be two implementing fragments, one printing on the standard output and the other storing the output text to a memory buffer.

```scala
@fragment
trait StandardOutputChannel extends OutputChannel {
  override def printText(text: String): Unit = print(text)
}

@fragment
trait MemoryOutputChannel extends OutputChannel {

  val outputBuffer = new StringBuilder()

  override def printText(text: String): Unit = outputBuffer.append(text)
}
```

Next, we will modify the printer fragments in such a way that they will become dependent on the `OutputChannel` and use the channel to print the contact textual representation. To express the dependency we will use the self-type of the fragment trait.

```scala
@fragment
trait ContactRawPrinter extends ContactPrinter {
  this: Contact with OutputChannel =>

  def printContact(): Unit = {
    printText(s"$firstName $lastName $nationality $male")
  }
}

@fragment
trait ContactPrettyPrinter extends ContactPrinter {
  this: Contact with OutputChannel =>

  def printContact(): Unit = {
    printText(
      s"""
         First Name: $firstName
         Second Name: $lastName
         Male: $male
         Nationality: $nationality
      """)
  }
}
```



```scala
val (prettyPrint, memoryOutput) = (args.contains("prettyPrint"), args.contains("memoryOutput"))

val contact = (prettyPrint, memoryOutput) match {
   case (true, true) => singleton[Contact with ContactPrettyPrinter with MemoryOutputChannel].!
   case (false, true) => singleton[Contact with ContactRawPrinter with MemoryOutputChannel].!
   case (true, false) => singleton[Contact with ContactPrettyPrinter with StandardOutputChannel].!
   case (false, false) => singleton[Contact with ContactRawPrinter with StandardOutputChannel].!
}
```

#### The `or` disjunctor

```scala
val contactKernel = singleton[Contact
   with (ContactRawPrinter or ContactPrettyPrinter)
   with (StandardOutputChannel or MemoryOutputChannel)]
```

```scala
val contact = contactKernel.!

contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA

contact.printContact()
```

#### Obtaining morph's alternative

```scala
println(contact.myAlternative)
```

#### The `asMorphOf` reshaper

```scala
val memoryPrettyPrinter = asMorphOf[ContactPrettyPrinter with MemoryOutputChannel](contact)
memoryPrettyPrinter.printContact()
```

```scala
println(memoryPrettyPrinter.myAlternative)
```

#### The `select` matcher

```scala
select[ContactRawPrinter](memoryPrettyPrinter) // it won't compile
```
The following `select` statement will compile despite Contact is not explicitly mentioned in the morh type, however, it is a dependency of ContactPrettyPrinter.

```scala
select[Contact with ContactPrettyPrinter](memoryPrettyPrinter)
```

```scala
select[MemoryOutputChannel](memoryPrettyPrinter) match {
   case None =>
   case Some(memChannel) =>
      println(memChannel.outputBuffer)
}
```