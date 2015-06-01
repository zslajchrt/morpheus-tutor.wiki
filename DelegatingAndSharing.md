## Delegating and Sharing

```scala
@dimension
trait Contact {
  val firstName: String
  val lastName: String
  val male: Boolean
  val email: String
  val nationality: Locale
}

case class ContactConfig(firstName: String,
                         lastName: String,
                         male: Boolean,
                         email: String,
                         nationality: Locale) extends Contact

@fragment
trait OfflineContact extends dlg[Contact] {
}

@fragment
trait OnlineContact extends dlg[Contact] {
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