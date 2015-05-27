## Adding some behaviour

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