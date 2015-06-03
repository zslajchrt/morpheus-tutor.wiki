## Using Morph as Fragment

   1. sss
   2. dfddfd

```scala
@dimension
trait EmailService {
  def sendMail(to: String, subject: String, msg: String)
}

@fragment
trait DummyEmailService extends EmailService {
  override def sendMail(to: String, subject: String, msg: String): Unit = {
    println(s"to: $to, subject: $subject, msg: $msg")
  }
}
```

```scala
val emailServiceCmp = singleton[DummyEmailService with EmailVerifier]
val emailService = emailServiceCmp.!
```

```scala
trait EmailChannelConfig {
  val emailSubject: String
}

case class DefaultEmailChannelConfig(emailSubject: String) extends EmailChannelConfig

@fragment
trait EmailChannel extends OutputChannel with dlg[EmailChannelConfig] {
  this: Contact with EmailService =>

  override def printText(text: String): Unit = {
    sendMail(email, emailSubject, text)
  }
}

```

```scala
implicit val emailServiceFrg = external[EmailService](emailService)
```

```scala
implicit val contactFrg = single[OfflineContact, Contact](ContactData("Pepa", "Novák", male = true, email = "pepa@gmail.com", Locale.CANADA))
implicit val emailChannelFrg = single[EmailChannel, EmailChannelConfig](DefaultEmailChannelConfig("Contact"))

val contactCmp = singleton[OfflineContact with 
   ContactPrettyPrinter with 
   EmailService with 
   EmailChannel]

val contact = contactCmp.!

contact.printContact()
```