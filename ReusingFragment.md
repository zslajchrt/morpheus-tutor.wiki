## Reusing Fragment Instance

```scala
@dimension
trait ContactPrinter {
  def printContact(): Unit
}
```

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

We need to pull the Contact fragment instance from the kernel of the morph, and incorporate it to another morph kernel.

```scala
implicit val contactFragInst = external(contact.kernel.fragmentHolder[Contact] match {
   case None => sys.error("unexpected")
   case Some(holder) => holder.proxy
})
```
   
```scala
val contact2 = if (!prettyPrint)
   singleton[Contact with ContactPrettyPrinter].!
      else
   singleton[Contact with ContactRawPrinter].!

contact2.printContact()
```