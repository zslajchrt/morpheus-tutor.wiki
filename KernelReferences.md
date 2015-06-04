## Kernel References

Kernel references are the key instrument in Morpheus used both internally, to implement a number of macros, and also 'externally' in applications.

The main purpose of kernel references is to allow referencing a morph kernel from various places in a code. Using the standard references for this purpose showed impractical and in many situations impossible.

The reason is that the kernel factory macros, such as `singleton`, generate a couple of types, e.g. the lowest upper bound of the model (LUB), which are assigned to abstract type members in the `MorphKernel` class. 

For example, the following method `useKernel` will not compile with a complaint about an unknown `printContact` member. The problem here is that the type of the contact is stored in the `LUB` member of `MorphKernel`, which is not declared in the argument.

```scala
def useKernel(kernel: MorphKernel[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel)]): Unit = {

val contact = kernel.~
contact.printContact // it will not compile, since LUB is not known yet
}

val kernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel)]

useKernel(kernel)
```

In order make it work, we would have to change the signature of the `useKernel` method.

```scala
  def useKernel(kernel: MorphKernel[(OfflineContact or OnlineContact) with
    (ContactRawPrinter or ContactPrettyPrinter) with
    (StandardOutputChannel or MemoryOutputChannel)] {
    type LUB = Contact with ContactPrinter with OutputChannel
  }): Unit = {

    val contact = kernel.~
    contact.printContact
  }

```

Not only is it illegible but also extremely error prone.

Morpheus may make using direct kernel references more easier in the future, nevertheless currently the concept of kernel references fully substitutes direct references and it even goes beyond it in several aspects. Some of them we will see in the following examples.

Before presenting the examples of kernel references we will prepare the morph kernel, which will be referenced.

```scala
val contactData = ContactData("Pepa", "Novák", male = true, email="pepa@depo.cz", Locale.CANADA)
implicit val offlineContactFrag = single[OfflineContact, Contact](contactData)
implicit val onlineContactFrag = single[OnlineContact, Contact](contactData)

val kernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel)]
```

In general, a kernel reference is a transformation of one morph model to another. The target model must be a valid sub-model of the source model. It is out of the scope of this tutorial to delve into the exact definition of a sub-model of a morph model. See this [article](https://github.com/zslajchrt/morpheus/wiki/KernelReferences) to obtain more information on this topic. Here we will make do with a simplified definition.

*Let `S` and `T` are two morph models and `A ∈ S` and `B ∈ S` are two alternatives from the models. `A` is a compatible alternative to `B` iff `lub[A] <:< lub[B]`, where `lub` means the least upper bound type.*

*Let `S` and `T` are two morph models. `T` model is a valid sub-model of `S` as long as for each alternative in `T` there exists a compatible alternative in `S`.*

The following statement is the first example of a kernel reference. 

```scala
val kernelRef: &[Contact] = kernel
```

The kernel references are instances of the `org.morpheus.&[T]` type, where `T` is the target sub-model type. In this case the target type is `Contact`, while the source model type is `(OfflineContact or OnlineContact) with (ContactRawPrinter or ContactPrettyPrinter) with (StandardOutputChannel or MemoryOutputChannel)`. Symbol `&` refers to C++, which uses the same symbol for references.

There is a implicit conversion macro, which converts a morph kernel instance into a kernel reference. This conversion macro validates in compile time whether the target model is a sub-model of the source model.

In order to use the sub-model we have to dereference the kernel reference. The result of this dereferencing is a morph kernel of the sub-model. The dereference macro's symbol `*` is again inspired in C++. 

```scala
val subKernel = *(kernelRef)
```



```scala
val subKernel: MorphKernel[Contact] {
   type LUB = Contact
   type ConformLevel = TotalConformance
} = *(kernelRef1)

```

```scala
println(subKernel.~.myAlternative.mkString("\n"))
```

```
org.cloudio.morpheus.tutor.chat.frag.step7.OfflineContact
org.cloudio.morpheus.tutor.chat.frag.step7.ContactRawPrinter
org.cloudio.morpheus.tutor.chat.frag.step7.StandardOutputChannel
```

```scala
println(subKernel.~.email)
```

```scala
val kernelRef: &[OfflineContact] = kernel
val subKernel = *(kernelRef)
//val subKernel: MorphKernel[OfflineContact] { type LUB = OfflineContact } = *(kernelRef)
subKernel.~.tryOnline()
```

```scala
val kernelRef: &[(OfflineContact or OnlineContact) with ContactPrinter] = kernel
val subKernel = *(kernelRef)
//val subKernel: MorphKernel[(OfflineContact or OnlineContact) with ContactPrinter] { type LUB = Contact with ContactPrinter } = *(kernelRef)
var contactCoord: Int = 1
val contactDimStr = promote[(OfflineContact or OnlineContact) with ContactPrinter](subKernel.defaultStrategy, contactCoord)
var contact = subKernel.!.remorph(contactDimStr)
contact.printContact
```

```scala
val kernelRef: &[(OfflineContact or OnlineContact) with 
   ContactPrinter with
   $[FunnyOutputChannel]] = kernel

val subKernel = *(kernelRef, single[FunnyOutputChannel])
//val subKernel: MorphKernel[(OfflineContact or OnlineContact) with ContactPrinter with FunnyOutputChannel] { type LUB = Contact with ContactPrinter with FunnyOutputChannel } = *(kernelRef, single[FunnyOutputChannel])

println(subKernel.~.myAlternative.mkString("\n"))
println(subKernel.~.printContact)
```

```
org.cloudio.morpheus.tutor.chat.frag.step7.OfflineContact
org.cloudio.morpheus.tutor.chat.frag.step7.ContactRawPrinter
org.cloudio.morpheus.tutor.chat.frag.step7.StandardOutputChannel
org.cloudio.morpheus.tutor.chat.frag.step11.FunnyOutputChannel
```

```scala
def tryMakeOnline(kernelRef: &[OfflineContact]): Unit = {
   val kernel = *(kernelRef)
   kernel.~.tryOnline()
}

tryMakeOnline(kernel)
```

```scala
def createContactKernel(): &[OfflineContact] = {
   kernel
}

val subKernel = *(createContactKernel())
subKernel.~.tryOnline()
```