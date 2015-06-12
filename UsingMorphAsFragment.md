## 12. Using Morph as Fragment

The objective of this lesson is to demonstrate how a morph instance can be used as a fragment in another morph. So far we have been making individual morphs not interacting with one another. However, it is often desirable that one morph, which encapsulates some complex dynamic structure, be used as a fragment in another, possibly also complex, morph. In this way we can reduce the complexity of a highly dynamic system, instead of having a super-complex monolith.

In order to show how this interaction between morphs can be accomplished in Morpheus, we will introduce a new morph representing a service for sending email messages. This service will be composed from other fragments than we use for the contact. In other words, we are going to have two *morph domains*, one for handling contacts and the other for emails. 

The interface for sending emails will be designed as a dimension. This will give us a useful abstraction for providing various implementations. At this stage we will make do with a dummy implementation of the service.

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

The composition of the email morph is very easy as its morph model contains just one fragment.

```scala
val emailServiceKernel = singleton[DummyEmailService]
val emailService = emailServiceKernel.!
emailService.sendMail("pepa@gmail.com", "Hello!", "Hello, Pepa!")
```

Now we will turn our attention to the contacts domain. The new email service opens a new way, in which we can 'print' a contact. We are going to extend the family of `OutputChannel` implementations by `EmailChannel`, which will utilize `EmailService`. This channel will be configurable with one property carrying the default email subject used for sending a contact via email.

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

The `EmailChannel` fragment depends on `Contact` and `EmailService`, what is manifested by its self-type. It means that we have to provide the new contact morph kernel with a fragment implementing `EmailService`. The `external` macro serves exactly this purpose. Its type argument specifies the fragment type and the normal argument is used to pass an instance of that fragment type. In this case the fragment type is `EmailService` and its instance is the `emailService ` morph. 

The variable referring the email fragment instance is declared as implicit to override the default fragment factory.

```scala
implicit val emailServiceFrg = external[EmailService](emailService)
```

The rest of the code we should be familiar with.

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

If you are interested in a more complex version of this example you can consult the source code for this lesson available [here](https://github.com/zslajchrt/morpheus-tutor/blob/master/src/main/scala/org/cloudio/morpheus/tutor/chat/frag/step10/Session.scala).