## Fragment Wrappers

In the previous lesson we learn how to use dimension wrappers to decorate abstract methods in a dimension trait by optional behavior. In this lesson we will introduce another type of wrappers called *fragment wrappers*. In contrast to the dimension wrappers, which can be applied on any fragment implementing the wrapper's dimension, a fragment wrapper can wrap only a specific fragment. Such wrappers are usually used in situations when the dimension is too abstract for the wrapper's behavior and therefore it must be associated with a particular implementation.

The goal of this part is to

   1. Create a simple fragment wrapper
   2. Use delegation to configure the wrapper
   3. Incorporate the wrapper to the morph model as an optional component

Let us concentrate on the `MemoryOutputChannel` fragment. It contains a reference to the buffer for storing the printed text. Since the size of this buffer is not limited in any way, there is a risk that it may overflow. Our task is to provide some protection of this buffer, which will prevent the printer from overflowing the buffer's limit. This limit will be a configurable property of the `BufferWatchDog` fragment wrapper, which implements the protection mechanism.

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