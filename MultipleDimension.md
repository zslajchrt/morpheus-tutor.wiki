## Multiple Dimensions

```scala
@dimension
trait OutputChannel {
  def printText(text: String): Unit
}
```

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

#### Using Morph Disjunctor `or`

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

#### Reshaping by `asMorphOf`

```scala
    val memoryPrettyPrinter = asMorphOf[ContactPrettyPrinter with MemoryOutputChannel](contact)
    memoryPrettyPrinter.printContact()
```

```scala
    println(memoryPrettyPrinter.myAlternative)
```

#### `select` macro 

```scala
    select[MemoryOutputChannel](memoryPrettyPrinter) match {
      case None =>
      case Some(memChannel) =>
        println(memChannel.outputBuffer)
    }
```