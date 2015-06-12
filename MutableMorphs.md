## 8. Mutable Morphs

So far we have been working with so-called *immutable morphs*. The name expresses the fact that a morph does not change its internal state when a `remorph` method is being called on it and the result is a freshly created instance of another morph. It allows us to write our code in a "clean" functional way. This type of morph is useful in situations when there is no need to store the morph out of the scope of the current call stack (like a request handling) or when a developer wishes to keep various versions of morphs in a storage like an HTTP session.

However, there are situations, in which we would prefer to have a single instance of a morph, which would be able to reshape itself internally. Morpheus offers such a morph, which is called *mutable*. A mutable morph follows the delegation pattern and wraps another morph - the delegate, which is immutable. The delegate is held by a `volatile` mutable reference field in the mutable morph instance. This field is the only mutable element in the mutable morph and it is updated upon a call to a `remorph` method, as long as the call results in a change in the composition of the immutable delegate.

To obtain the mutable version of the morph we will call the `~` accessor on the kernel as shown in the following code.

```scala
val contactKernel = singleton[Contact with (ContactRawPrinter or ContactPrettyPrinter) with (StandardOutputChannel or MemoryOutputChannel)]
val contact = contactKernel.~
```

Then we can work with the morph as usual.

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA
```

All mutable morphs implement the `org.morpheus.MutableMorphMirror` trait extending `org.morpheus.MorphMirror`, which we already know from previous lessons. It means that we can call the two `remorph` methods to reshape the morph.

```scala
var altNum: Int = 0
val morphStrategy = promote[contactKernel.Model](altNum)
contact.remorph(morphStrategy)

contact.printContact()
```

There is, however, a small difference in the semantics of the `remorph` in contrast to the immutable variant. The mutable versions update the internal reference of the morph and the return value is the new immutable delegate morph, not the mutable one. The return value is usually ignored since it the immutable delegate can be obtained by the `delegate` method from the mutable mirror trait.

```scala
altNum = 3
contact.remorph()

select[MemoryOutputChannel](contact) match {
   case None =>
      contact.printContact()
   case Some(memChannel) =>
      contact.printContact()
      println(memChannel.outputBuffer)
}
```

#### Morphing from within a morph

So far we have been remorphing a morph explicitly from the outside of the morph by creating or updating a morphing strategy and invoking a `remorph` method. So it is the user of a morph, who must know lots of details about the internal structure of the morph or its kernel. Also the user must interact with the Morpheus API, like the morph mirrors, morphing strategies and so on. A much better design would be to shield the user from such details and wrap these reshaping activities in a special fragment that becomes a component of the morph.

We will examine this idea approach in the following example. Let's create two fragments, the former one will be changing the style of printing, while the latter one will be switching the output channel.

```scala
@fragment
trait PrinterControl {
  this: ContactRawPrinter or ContactPrettyPrinter =>


  def rawPrint(): Unit = {
    remorph(this, 0)
  }

  def prettyPrint(): Unit = {
    remorph(this, 1)
  }
}

@fragment
trait OutputControl {
  this: StandardOutputChannel or MemoryOutputChannel =>


  def useStandardOutput(): Unit = {
    remorph(this, 0)
  }

  def useMemoryOutput(): Unit = {
    remorph(this, 1)
  }
}
```

There is a couple of interesting new things in the those new fragments.

Firstly, it is the presence of the `or` disjunctor in the self-type of the fragments what looks rather strange. So far we have been using the self-type to specify a list of fragments on which the fragment depends. Here, however, the 'or' in the self-type suggest some optionality in the dependencies.

Morpheus goes beyond this classical interpretation of the self-type as the list of dependencies. Instead, it considers the self type of a fragment as a regular morph type. This morph type is interpreted as a requirement for the morph model, of which the fragment will become a part. In other words, before a fragment becomes a part of a morph, it is verified that the morph model defined by the fragment's self type is a valid sub model of the model of the morph under construction. We will be dealing with morph sub models later on in this tutorial, so for the time being we will make do with  intuition.

Secondly, the bodies of the methods contain the invocation of the `remorph` macro. This macro causes remorphing of the **mutable** morph containing the fragment, which invokes the macro. The first argument is `this` reference of the invoking fragment and the second argument takes the number of the alternative to which the owning morph will be reshaped. The number of the alternative must correspond to the morph sub model defined by the fragment's self-type as described above. The `remorph` macro constructs (in compile-time) a special mapping between the fragment's submodel and the main morph model. The mapping is used for translating the set of alternatives from the sub model to the alternatives from the main model.

Now we are ready to incorporate the two new controller fragments into the contact morph model.

```scala
val contactKernel = singleton[PrinterControl with OutputControl with Contact with (ContactRawPrinter or ContactPrettyPrinter) with (StandardOutputChannel or MemoryOutputChannel)]
val contact = contactKernel.~
```

Intuitively, the self-types of the new fragments will be satisfied as both sub models can be found at proper positions in the main morph model.

Repeated invocation of the controller methods on the contact morph causes cumulative reshaping of the morph.

```scala
contact.useStandardOutput()
contact.printContact()

contact.rawPrint()
contact.printContact()

contact.prettyPrint()
contact.printContact()

contact.useMemoryOutput()
contact.printContact()
```

In the end of this lesson we will see how wrapping the morphing code to special fragments makes the integration with Java pretty seamless. We will use the same approach as in a previous lesson and specify the type of the contact morph, now extended by the two new controllers, by a generic parameter.

```java
public class ContactClient {

    public static <T extends Contact & ContactPrinter & PrinterControl> void useContact(T contactPrinter, boolean mode) {
        if (mode) {
            contactPrinter.prettyPrint();
        } else {
            contactPrinter.rawPrint();
        }
        contactPrinter.printContact();
    }
}
```

The `useContact` method can remorph the contact simply by calling the controller methods.

```scala
ContactClient.useContact(contact, true)
```
