## 9. Delegating and Sharing

In this lesson we will be dealing with the delegating and sharing capabilities of Morpheus. We will see how these features can used to
* Initialize a fragment before the construction of a morph kernel
* Share the state among fragments

First, let us make some changes in the design. In the chat application the contact entity assumes various states such as being online or offline. This fact leads us to make the contact a dimension. Another change is to make the contact immutable, i.e. changing `var`s to `val`s in its body.

```scala
@dimension
trait Contact {
  val firstName: String
  val lastName: String
  val male: Boolean
  val nationality: Locale
}
```

There will be two fragments extending the `Contact` trait, each representing a particular state of a contact. The two fragments will coexist in the same morph kernel, which will choose the right one when composing a morph. Although the two fragments are instantiated independently, it is natural to require that there be only one instance of the `Contact` ancestor shared by the two fragment instances in the kernel. This can be achieved by marking the shared trait with the `dlg` markup.

```scala
@fragment
trait OfflineContact extends dlg[Contact] {
}

@fragment
trait OnlineContact extends dlg[Contact] {
}
```

The `dlg` markup informs Morpheus that the fragment expects an instance of the marked trait as the argument when instantiated. This means that before creating the morph kernel we have to create an instance of `Contact` and pass it to the fragment's factory. Therefore it will be convenient to have a default implementation of `Contact`.

```scala
case class ContactConfig(firstName: String,
                         lastName: String,
                         male: Boolean,
                         nationality: Locale) extends Contact
```

Now we can instantiate the morph. We will override the default fragment factories for the new fragments with two implicit values, each containing a factory. The `single` macro creates a singleton factory having two type-arguments. The first type is the fragment type and the second is the wrapped trait's type (marked by `dlg`). The only normal argument is that which accepts the instance used as the delegate in the fragment instance under construction.

```scala
val contactCfg = ContactConfig("Pepa", "Novák", male = true, Locale.CANADA)
implicit val offlineContactFrag = single[OfflineContact, Contact](contactCfg)
implicit val onlineContactFrag = single[OnlineContact, Contact](contactCfg)

val contactKernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel)]
val contact = contactKernel.~
```

In order to show how the current composition of a morph is to be determined from within a fragment instance, we will modify the `ContactPrettyPrinter` so as to reflect the contact status.

```scala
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

The self-type of the fragment specifies that the morph model of the kernel must contain `(OfflineContact or OnlineContact) with OutputChannel` sub-model, i.e. two alternatives, one for each contact status.

The `printContact` method uses the `select` macro to obtain the delegate of the current mutable morph so that it can distinguish between the two contact states.

Since there are now three independent dimensions we will create a stack of three partial promoting strategies.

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

By adjusting various coordinates we will verify the dynamics of the morph.

```scala
contactCoord = 1 // online
printerCoord = 1 // pretty print
channelCoord = 0 // standard output

contact.remorph
contact.printContact()
```