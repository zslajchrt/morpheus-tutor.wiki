## Kernel References Use Cases


#### Morph Kernel Factory 

```scala
object ContactKernelFactory {

  var printerCoord: Int = 0
  var channelCoord: Int = 0

  def makeContactKernel(firstName: String,
                        lastName: String,
                        male: Boolean,
                        email: String,
                        nationality: Locale): &[(OfflineContact or OnlineContact) with ContactPrinter] = {

    val contactData = ContactData(firstName, lastName, male,email, nationality)
    implicit val offlineContactFrag = single[OfflineContact, Contact](contactData)
    implicit val onlineContactFrag = single[OnlineContact, Contact](contactData)

    val contactModel = parse[(OfflineContact or OnlineContact) with
      (ContactRawPrinter or ContactPrettyPrinter) with
      (StandardOutputChannel or MemoryOutputChannel)](true)

    val rootStr = rootStrategy(contactModel)
    val printerDimStr = promote[ContactRawPrinter or ContactPrettyPrinter](rootStr, printerCoord)
    val channelDimStr = promote[StandardOutputChannel or MemoryOutputChannel](printerDimStr, channelCoord)

    val contactKernel = singleton(contactModel, channelDimStr)

    contactKernel
  }

}
```

```scala
val contactKernelRef = ContactKernelFactory.makeContactKernel("Pepa", "Novák", male = true, email="pepa@depo.cz", Locale.CANADA)
val contactKernel = *(contactKernelRef)
val contact = contactKernel.~
```

```scala
// Print both the visible and hidden fragments
println(contact.myAlternative)
```

```
List(org.cloudio.morpheus.tutor.chat.frag.step7.OfflineContact, org.cloudio.morpheus.tutor.chat.frag.step7.ContactRawPrinter, org.cloudio.morpheus.tutor.chat.frag.step7.StandardOutputChannel)
```

```scala
// Altering the visible dimension should not affect the hidden dimensions
var contactCoord: Int = 1
val contactDimStr = promote[OfflineContact or OnlineContact](contactKernel.defaultStrategy, contactCoord)
contact.remorph(contactDimStr)
println(contact.myAlternative)
```

```scala
// Controlling the hidden dimensions
ContactKernelFactory.printerCoord = 1
ContactKernelFactory.channelCoord = 0
contact.remorph(contactDimStr)
println(contact.myAlternative)
```

#### Morph Visitor

#### Morph Status Controller

