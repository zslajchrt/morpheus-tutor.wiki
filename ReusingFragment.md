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

We need to pull the `Contact` fragment instance from the morph's kernel and incorporate it to another morph kernel. One way to do this is to invoke `fragmentHolder` method, which looks for the fragment identified by the type argument and returns `Option[F]`, where `F` is the fragment type being searched for. 

```scala
val contactFragInst = contact.kernel.fragmentHolder[Contact] match {
   case None => sys.error("unexpected")
   case Some(holder) => holder.proxy
}
```

*Note:
Although this procedure is quite straightforward, it is not the best one, since it must handle the situation when the fragment is not found. We know, however, that the kernel must contain the Contact fragment because it is present in both versions of the morph type. As well as Morpheus should know it already in compile time. Unfortunately, in this case the morph type gets lost and Morpheus cannot analyse the common morph type. There are, however, other ways to extract a fragment type-safely and without such a boiler plate by means of so called __kernel references__, which we will be dealing with later on. For time being one may consult the source code of this lesson for the alternative approaches.*

```scala
implicit val contactFragFactory = external(contactFragInst)
```

```scala
val contact2 = if (!prettyPrint)
   singleton[Contact with ContactPrettyPrinter].!
      else
   singleton[Contact with ContactRawPrinter].!

contact2.printContact()
```