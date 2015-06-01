## Delegating and Sharing

In this lesson we will be dealing with the delegating and sharing capabilities of Morpheus. We will see how these features can used to
* Initialize a fragment before the construction of a morph kernel
* Share the state among fragments

Let's do first some changes in the design. In the chat application the contact entity assumes various states like being online or offline. This fact leads us making the contact a dimension. Another change is making the contact immutable, i.e. changing `var`s to `val`s in its body.

```scala
@dimension
trait Contact {
  val firstName: String
  val lastName: String
  val male: Boolean
  val nationality: Locale
}
```

There will be two fragments extending the `Contact` trait, each representing a particular state of a contact. The two fragments will coexist in the same morph kernel, which will pick the right one when composing of a morph. Although the two fragments are instantiated independently, it is natural to require that there is only one instance of the `Contact` ancestor shared by the two fragment instances in the kernel. It can be achieved by `decorating` the shared trait by the `dlg` markup.

```scala
@fragment
trait OfflineContact extends dlg[Contact] {
}

@fragment
trait OnlineContact extends dlg[Contact] {
}
```

The `dlg` markup informs Morpheus that the fragment expects an instance of the marked trait as the argument when instantiated. It means that before creating the morph kernel we have to create an instance of `Contact` and pass it to the fragment's factory. Therefore it will be handy to have some implementation of `Contact`.

```scala
case class ContactConfig(firstName: String,
                         lastName: String,
                         male: Boolean,
                         email: String,
                         nationality: Locale) extends Contact
```



```scala
@dimension
trait ContactPrinter {
  def printContact(): Unit
}

@fragment
trait ContactRawPrinter extends ContactPrinter {
  this: Contact with OutputChannel =>

  def printContact(): Unit = {
    printText(s"$firstName $lastName $nationality $male")
  }
}

@fragment
trait ContactPrettyPrinter extends ContactPrinter {
  this: (OfflineContact or OnlineContact) with OutputChannel =>

  def printContact(): Unit = {
    select[Contact](this) match {
      case None =>
      case Some(contact) =>
        printText(
          s"""
         First Name: ${contact.firstName}
         Second Name: ${contact.lastName}
         Male: ${contact.male}
         Nationality: ${contact.nationality}
      """)

        contact match {
          case offline: OfflineContact =>
            println("is offline")
          case online: OnlineContact =>
            println("is online")
        }
    }

  }
}
```

```scala
val contactCfg = ContactConfig("Pepa", "Novák", male = true, email = "pepa@gmail.com", Locale.CANADA)
implicit val offlineContactFrag = single[OfflineContact, Contact](contactCfg)
implicit val onlineContactFrag = single[OnlineContact, Contact](contactCfg)

val contactKernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel)]
val contact = contactKernel.~
```

```scala
var contactCoord: Int = 0
val contactDimStr = promote[OfflineContact or OnlineContact](contactKernel.defaultStrategy, contactCoord)
var printerCoord: Int = 0
val printerDimStr = promote[ContactRawPrinter or ContactPrettyPrinter](contactDimStr, printerCoord)
var channelCoord: Int = 0
val channelDimStr = promote[StandardOutputChannel or MemoryOutputChannel](printerDimStr, channelCoord)
contact.remorph(channelDimStr)

contact.printContact()
```

```scala
contactCoord = 1 // online
printerCoord = 1 // pretty print
channelCoord = 0 // standard output

contact.remorph
contact.printContact()
```