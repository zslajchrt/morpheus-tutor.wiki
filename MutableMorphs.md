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