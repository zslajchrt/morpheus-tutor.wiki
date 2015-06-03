## Fragment Wrappers

   1. Creating a simple fragment wrapper
   2. Using delegation to configure the wrapper
   3. Incorporating the wrapper to the morph model as an optional component

```scala
trait BufferWatchDogConfig {
  val bufferWatchDogLimit: Int
}

case class DefaultBufferWatchDogConfig(bufferWatchDogLimit: Int) extends BufferWatchDogConfig
```

```scala
@fragment @wrapper
trait BufferWatchDog extends MemoryOutputChannel with dlg[BufferWatchDogConfig] {

  override def printText(text: String): Unit = {
    super.printText(text)
    if (outputBuffer.size > bufferWatchDogLimit) {
      throw new IllegalStateException("Full")
    }
  }
}
```

```scala
implicit val bufWDFrag = single[BufferWatchDog, BufferWatchDogConfig](DefaultBufferWatchDogConfig(10))
```

```scala
val contactData = ContactData("Pepa", "Novák", male = true, email="pepa@depo.cz", Locale.CANADA)
implicit val offlineContactFrag = single[OfflineContact, Contact](contactData)
implicit val onlineContactFrag = single[OnlineContact, Contact](contactData)
```

```scala
val contactKernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or (MemoryOutputChannel with \?[BufferWatchDog])) with
   \?[NewLineAppender] with
   \?[ChannelMonitor]]
```

```scala
var contactCoord: Int = 1
val contactStr = promote[OfflineContact or OnlineContact](
   RootStrategy[contactKernel.Model](), contactCoord)

var printerCoord: Int = 1
val printerStr = promote[ContactRawPrinter or ContactPrettyPrinter](
   contactStr, printerCoord)

var channelCoord: Int = 1
val channelStr = promote[StandardOutputChannel or MemoryOutputChannel](
   printerStr, channelCoord)

var bufferCoord: Int = 1
val bufferWatchDogStr = promote[\?[BufferWatchDog]](channelStr, bufferCoord)

var channelWrappersCoord: Int = 3
val wrappersStr = promote[\?[ChannelMonitor] with \?[NewLineAppender]](
   bufferWatchDogStr, channelWrappersCoord)

var contact = contactKernel.!
contact = contact.remorph(wrappersStr)
```

```scala
contact.printContact()
```