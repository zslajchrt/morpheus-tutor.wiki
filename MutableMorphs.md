## Mutable Morphs

So far we have been working with so-called *immutable morphs*. The name expresses the fact that a morph does not change its internal state when a `remorph` method is being called on it and the result is a freshly created instance of another morph. It allows us to write our code in a "clean" functional way. This type of morph is useful in situations when there is no need to store the morph out of the scope of the current call stack (like a request handling) or when a developer wishes to keep various versions of morphs in a storage like an HTTP session.

However, there are situations, in which we would prefer to have a single instance of a morph, which would be able to reshape itself internally. It 

Besides it, Morpheus offers 
Wrapper, Delegate, There is only one mutable member in such a morph, which holds a reference to an immutable delegate morph.

```scala
val contactKernel = singleton[Contact with (ContactRawPrinter or ContactPrettyPrinter) with (StandardOutputChannel or MemoryOutputChannel)]
val contact = contactKernel.~
```

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA
```

```scala
var altNum: Int = 0
val morphStrategy = promote[contactKernel.Model](altNum)
contact.remorph(morphStrategy)

contact.printContact()
```

```scala
altNum = 3
contact.remorph()

select[MemoryOutputChannel](contact) match {
   case None =>
      contact.printContact()
   case Some(memChannel) =>
      contact.printContact()
      println(memChannel.outputBuffer)
}
```

```scala
@fragment
trait PrinterControl {
  this: ContactRawPrinter or ContactPrettyPrinter =>


  def rawPrint(): Unit = {
    remorph(this, 0)
  }

  def prettyPrint(): Unit = {
    remorph(this, 1)
  }
}

@fragment
trait OutputControl {
  this: StandardOutputChannel or MemoryOutputChannel =>


  def useStandardOutput(): Unit = {
    remorph(this, 0)
  }

  def useMemoryOutput(): Unit = {
    remorph(this, 1)
  }
}
```

```scala
val contactKernel = singleton[PrinterControl with OutputControl with Contact with (ContactRawPrinter or ContactPrettyPrinter) with (StandardOutputChannel or MemoryOutputChannel)]
val contact = contactKernel.~
```

```scala
contact.useStandardOutput()
contact.printContact()
contact.rawPrint()
contact.printContact()
contact.prettyPrint()
contact.printContact()
```

```java
public class ContactClient {

    public static <T extends Contact & ContactPrinter & PrinterControl> void useContact(T contactPrinter, boolean mode) {
        if (mode) {
            contactPrinter.prettyPrint();
        } else {
            contactPrinter.rawPrint();
        }
        contactPrinter.printContact();
    }
}
```

```scala
ContactClient.useContact(contact, true)
```