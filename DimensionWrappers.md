## Dimension Wrappers

The subject of this and the following lesson is dedicated to using fragments as [stackable modifications](http://www.artima.com/scalazine/articles/stackable_trait_pattern.html). These stackable modifications are usually used for the same tasks as aspect-oriented programming is targeting, i.e. logging, profiling, parameter validation, security etc. For such tasks AOP coins term *cross-cutting* concerns.

In Morpheus these stackable fragments are called *wrappers*. There are two types of them: dimension and fragment wrappers. The difference lies in the way they override their inherited methods. A dimension wrapper is designed to override a dimension, i.e. abstract methods only (by means of `abstract override`), while a fragment wrapper is used to override a fragment's methods (by means `override`). A wrapper can be either a dimension or a fragment wrapper, but not both.

In this part we will be dealing with the dimension wrappers.

A dimension wrapper is a trait, which inherits from exactly one dimension and is annotated with two annotations `dimension` and `wrapper`. The methods selected for overriding are decorated with `abstract override`. The following example introduces two dimension wrappers of the `OutputChannel` dimension, one calculating the number of characters written to the channel, and the other appending a new-line character to the string being printed.

```scala
@dimension
@wrapper
trait ChannelMonitor extends OutputChannel {

  private var totalChars_ = 0

  def totalChars = totalChars_

  abstract override def printText(text: String): Unit = {
    super.printText(text)
    totalChars_ += text.length
  }
}

@dimension
@wrapper
trait NewLineAppender extends OutputChannel {
  abstract override def printText(text: String): Unit = {
    super.printText(text + "\n")
  }
}
```

When constructing a morph type, wrappers are inserted right next to the fragment they wrap. In the following snippet the two fragments are put to the end of the model type right after `(StandardOutputChannel or MemoryOutputChannel)`. The lowest upper bound of these two channels is `OutputChannel`, which is exactly the dimension that the two wrappers are designed to wrap.

```scala
val contactData = ContactData("Pepa", "Novák", male = true, email = "pepa@depo.cz", Locale.CANADA)
implicit val offlineContactFrag = single[OfflineContact, Contact](contactData)
implicit val onlineContactFrag = single[OnlineContact, Contact](contactData)

val contactKernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel) with
   \?[NewLineAppender] with
   \?[ChannelMonitor]]
```

The `\?[F]` markup is a shortcut for `(Unit or F)` making `F` optional. The `Unit` type plays the role of the *unit* fragment in the Morpheus type algebra. Simply put, for every valid fragment `F` it holds that `F with Unit == F`. Similarly, the `/?[F]` markup is a shortcut for `(F or Unit)`, where the `F` fragment is *promoted*.

In order to control all dimensions in the model easily, we will create a stack of morphing strategies. We will not dedicate a separate dimension for each wrapper, instead we will put them on one dimension defined by sub-model type `\?[ChannelMonitor] with \?[NewLineAppender]`. This sub-model can be rewritten as `(Unit or ChannelMonitor) with (Unit or NewLineAppender)` and consists of four alternatives:
   1. `Unit with Unit == Unit`
   2. `ChannelMonitor with Unit == ChannelMonitor`
   3. `Unit with NewLineAppender == NewLineAppender`
   4. `ChannelMonitor with NewLineAppender`

```scala
var contactAltNum: Int = 1
val contactStr = promote[OfflineContact or OnlineContact](
   RootStrategy[contactKernel.Model](), contactAltNum)

var printerAltNum: Int = 1
val printerStr = promote[ContactRawPrinter or ContactPrettyPrinter](
   contactStr, printerAltNum)

var channelAltNum: Int = 0
val channelStr = promote[StandardOutputChannel or MemoryOutputChannel](
   printerStr, channelAltNum)

var channelWrappersAltNum: Int = 3 // 3 == ChannelMonitor with NewLineAppender
val wrappersStr = promote[\?[ChannelMonitor] with \?[NewLineAppender]](
   channelStr, channelWrappersAltNum)

var contact = contactKernel.!
contact = contact.remorph(wrappersStr)
println(s"Morph composition: ${contact.myAlternative}")
contact.printContact()

select[ChannelMonitor](contact) match {
   case None =>
   case Some(chMon) => println(s"Characters written: ${chMon.totalChars}")
}
```