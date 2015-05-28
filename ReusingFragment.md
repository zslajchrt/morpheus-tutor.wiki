## Reusing Fragment Instance

In this lesson we will learn how Morpheus works with abstractions, how we can reuse a fragment instance in another morph kernel and how morphs can be used in a Java code.

### Abstracting Contact Printer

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

### Reusing Contact Fragment Instance

Let's suppose we want to provide some serialization of a contact. This feature can again be expressed by means of a dimension trait:

```scala
@dimension
trait ContactSerializer {
  def serializeContact: String
}
```

A simple JSON implementation can look like this:

```scala
@fragment
trait JsonContactSerializer extends ContactSerializer {
  this: Contact =>

  def serializeContact: String = {
    s"""
      {
         'firstName': '$firstName',
         'lastName': '$lastName',
         'male': $male,
         'nationality': '$nationality',
      }
    """
  }
}
```

We could now make a new morph using `singleton`, however, it would create a new instance of `Contact` and we would have to initialize its fields again. Instead, we are going to reuse the contact fragment, which has already been initialized in the previous paragraph.

First, we have to pull the `Contact` fragment instance from the original morph's kernel. The kernel of a morph is accessible through method `kernel`.

```scala
val contactKernel = contact.kernel
```

One way to pull a fragment from a kernel is to invoke `fragmentHolder` method on it, which looks for the fragment identified by the type argument and returns `Option[F]`, where `F` is the fragment type being searched for. 

```scala
val contactFragInst = contact.kernel.fragmentHolder[Contact] match {
   case None => sys.error("unexpected")
   case Some(holder) => holder.proxy
}
```

*Note:
Although this procedure is quite straightforward, it unnecessarily handles the situation when the fragment is not found. It will be fixed in the future. There are other ways to extract a fragment type-safely by means of so called __kernel references__, which we will be dealing with later on. For the time being one may consult the source code of this lesson for the alternative approaches.*

When Morpheus is creating a kernel from a morph type, it is looking for fragment factories for all fragments that occur in the morph type. The lookup mechanism is based on Scala implicit values. For every fragment type, the `singleton` macro generates an implicit parameter, which is by default satisfied by an implicit macro supplying the singleton factory (creating a new instance of the fragment just once). This behavior can be overridden by declaring an implicit value holding a custom fragment factory. There is a couple of predefined fragment factory macros, but our needs fits best the `external` macro, which creates a fragment factory producing an already existing fragment instance.

```scala
implicit val contactFragInst = external(contactFragment)
```

This declaration overrides the default fragment factory and the new kernel will be initialized with the factory delivering the existing contact fragment.

```scala
val contactSerialKernel = singleton[Contact with JsonContactSerializer]
```

We can verify that the contact state is reused by calling `serialize` and printing its result.

```scala
val contactJson = contactSerialKernel.!.serializeContact
println(contactJson)
```

### Using Morphs In Java

The ability to interoperate with Java (or other JVM languages) is a key requirement for Morpheus. In the following example we will see that this is pretty seamless.

Let's create a Java class having one static method consuming a morph consisting of `Contact` and `ContactPrinter` fragments. Although it may sound challenging to express the type of such a morph in Java, it is actually very easy. We can express it by means of a generic type with upper bound `T extends Contact & ContactPrinter`.

```java
public class ContactClient {

    public static <T extends Contact & ContactPrinter> void useContact(T contactPrinter) {
        contactPrinter.printContact();
        String fn = contactPrinter.firstName();
        String ln = contactPrinter.lastName();
    }

}
```

Having the Java class ready, we can pass the morph to the `useContact` method. 

```scala
ContactClient.useContact(contact)
```

