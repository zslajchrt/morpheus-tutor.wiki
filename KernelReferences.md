## Kernel References

```scala
val contactData = ContactData("Pepa", "Novák", male = true, email="pepa@depo.cz", Locale.CANADA)
implicit val offlineContactFrag = single[OfflineContact, Contact](contactData)
implicit val onlineContactFrag = single[OnlineContact, Contact](contactData)

val kernel = singleton[(OfflineContact or OnlineContact) with
   (ContactRawPrinter or ContactPrettyPrinter) with
   (StandardOutputChannel or MemoryOutputChannel)]
```

```scala
val kernelRef: &[Contact] = kernel
```

```scala
val subKernel = *(kernelRef)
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