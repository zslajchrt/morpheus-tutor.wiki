## Adding some behaviour

In this second part of the tutorial we will add some simple behaviour to the `Contact` entity. We will not be doing any intervention in that entity, instead we will create a new, purely behavioural fragment.

```scala
@fragment
trait ContactPrinter {
  this: Contact =>

  def printContact(): Unit = {
    println(s"$firstName $lastName $nationality $male")
  }
}
```

```scala
val contact = singleton[Contact with ContactPrinter].!
```

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA

contact.printContact()
```