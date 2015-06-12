## 3. Abstracting Contact Printer

The `ContactPrinter` fragment is the obvious candidate for the abstraction, since there are many ways to print a contact. Let's make the `ContactPrinter` a pure trait (i.e. with abstract methods only) and mark it by means of the `dimension` annotation. This annotation informs Morpheus that this is not a fragment trait but an abstraction. Morpheus generates special classes for all dimensions needed by so called *dimension wrappers*. We will talk about them later on.

```scala
@dimension
trait ContactPrinter {
  def printContact(): Unit
}
```

There will be two fragments implementing the `ContactPrinter` dimension differing in the style they print a contact. 

```scala
@fragment
trait ContactRawPrinter extends ContactPrinter {
  this: Contact =>

  def printContact(): Unit = {
    println(s"$firstName $lastName $nationality $male")
  }
}

@fragment
trait ContactPrettyPrinter extends ContactPrinter {
  this: Contact =>

  def printContact(): Unit = {
    println(
      s"""
         First Name: $firstName
         Second Name: $lastName
         Male: $male
         Nationality: $nationality
      """)
  }
}
```

The value of `prettyPrint` determines which printing fragment will be merged with the contact.

```scala
val prettyPrint = true

val contact = if (prettyPrint)
   singleton[Contact with ContactPrettyPrinter].!
      else
   singleton[Contact with ContactRawPrinter].!
```

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA

contact.printContact()
```
