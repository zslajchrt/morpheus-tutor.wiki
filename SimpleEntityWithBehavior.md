## 2. Adding Some Behavior

In this second part of the tutorial we will add some simple behavior to the `Contact` entity. We will not be doing any intervention in that entity, instead we will create a new, purely behavioral fragment, which will add the desired behavior to `Contact`.

To start, let's do something really simple. For instance, we may want that the `Contact` be capable of printing its data to the console. The `ContactPrinter` fragment contains method `printContact`, which prints the four members from `Contact` on the console. Instead of extending from Contact, the new fragment expresses its *dependency* on `Contact` by the self-type. It may remind us the Cake Pattern used as an alternative to dependency injection.

```scala
@fragment
trait ContactPrinter {
  this: Contact =>

  def printContact(): Unit = {
    println(s"$firstName $lastName $nationality $male")
  }
}
```

In Scala, we would merge the two fragments into one object by means of the `new` and `with` keywords.

```scala
val contact = new Contact with ContactPrinter
```

In Morpheus it is not much more different. Instead of `new` we use the `singleton` macro and `!` or `~` morph accessor.

```scala
val contact = singleton[Contact with ContactPrinter].!
```

Now we can initialise the contact members and print the contact.

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA

contact.printContact()
```

In the [next lesson](ReusingFragment) we will abstract the printing capability. The goal is to illustrate the problem of reusing a part of one object as a part of another object.
