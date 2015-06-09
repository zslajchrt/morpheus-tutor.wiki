## Kernel References Use Cases

This lesson presents a couple of kernel references use cases along with some new stuff.

#### Morph Kernel Factory 

Kernel references open new ways to separate abstract parts of an application from concrete ones. One of the popular design patterns having such a separation in its heart, is the abstract factory. This example presents an adaptation of this design pattern to Morpheus.

In order to design such a factory properly, we have to find the division line between the abstract and concrete stuff. In our chat application it means to specify an abstract morph model describing well the behaviour of the modelled system, i.e. the chat contact, while being general enough at the same time, so as to give freedom for providing a rich variety of implementations.

Let us define the minimum behavior of the contact as follows. The morph model must allow
   * Switching the contact status between offline and online modes
   * Printing the contact

These behavioral requirements can be satisfied by this morph model type:

```scala
(OfflineContact or OnlineContact) with ContactPrinter
```

Since the contact's members are immutable, the factory must allow passing their values to its abstract factory method.

Now we can specify the factory's interface.

```scala
trait ContactKernelFactory {

  def makeContactKernel(firstName: String,
                        lastName: String,
                        male: Boolean,
                        email: String,
                        nationality: Locale): &[(OfflineContact or OnlineContact) with ContactPrinter]

}
```

The default implementation of this factory will essentially contain the code from the previous lessons up to some exceptions. 

```scala
object DefaultContactKernelFactory extends ContactKernelFactory {

   var printerCoord: Int = 0
   var channelCoord: Int = 0

   def makeContactKernel(firstName: String,
                         lastName: String,
                         male: Boolean,
                         email: String,
                         nationality: Locale
    ): &[(OfflineContact or OnlineContact) with ContactPrinter] = {

    val contactData = ContactData(firstName, lastName, male,email, nationality)
    implicit val offlineContactFrag = single[OfflineContact, Contact](contactData)
    implicit val onlineContactFrag = single[OnlineContact, Contact](contactData)

    // Use the parse macro to parse the morph model
    val contactModel = parse[(OfflineContact or OnlineContact) with
      (ContactRawPrinter or ContactPrettyPrinter) with
      (StandardOutputChannel or MemoryOutputChannel)](true)

    // Prepare the default strategy of the kernel. The strategy deals with two dimensions only:
    // ContactPrinter and OutputChannel. The Contact dimensions is left free for the sake of the consumer.
    val rootStr = rootStrategy(contactModel)
    val printerDimStr = promote[ContactRawPrinter or ContactPrettyPrinter](rootStr, printerCoord)
    val channelDimStr = promote[StandardOutputChannel or MemoryOutputChannel](printerDimStr, channelCoord)
    
    // Create the kernel by the overloaded version of the singleton macro allowing specifying
    // the default strategy.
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

```scala
trait ContactStatusVisitor[T] {
  def visitOfflineContact(contact: OfflineContact): T

  def visitOnlineContact(contact: OnlineContact): T
}

class ContactStatusAcceptor(contactStatusRef: &[(OfflineContact or OnlineContact)]) {

  private val contactStatus = *(contactStatusRef).~

  def acceptVisitor[T](vis: ContactStatusVisitor[T]): T = {
    // refresh the status, it does not re-instantiate the proxy's delegate unless its composition changes
    //contactStatus.remorph()

    contactStatus.remorph() match {
      case c: OfflineContact => vis.visitOfflineContact(c)
      case c: OnlineContact => vis.visitOnlineContact(c)
      case _ => sys.error("Unexpected status")
    }
  }
}
```

```scala
val contactAcceptor = new ContactStatusAcceptor(contactKernel.~) // using contactCmp.~ instead contactCmp links the reference with the source morph via its current alternatives
val contactVisitor = new ContactStatusVisitor[Unit] {

   override def visitOfflineContact(contact: OfflineContact): Unit = {
      println(s"${contact.lastName} is offline")
   }

   override def visitOnlineContact(contact: OnlineContact): Unit = {
      println(s"${contact.lastName} is online")
   }
}
```

```scala
contactAcceptor.acceptVisitor(contactVisitor)
contactCoord = 1
contactKernel.~.remorph()
contactAcceptor.acceptVisitor(contactVisitor)
```

#### Morph State Controller

```scala
class ContactStatusController(contactStatusRef: &[OfflineContact or OnlineContact]) {

  def setStatus(active: Boolean): Unit = {
    remorph(contactStatusRef, if (active) 1 else 0)
  }

}
```

```scala
val controller: ContactStatusController = new ContactStatusController(contactKernel)
controller.setStatus(false)
contactAcceptor.acceptVisitor(contactVisitor)

controller.setStatus(true)
contactAcceptor.acceptVisitor(contactVisitor)
```