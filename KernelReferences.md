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
val kernelRef1: &[Contact] = kernel
```

```scala
val subKernel1 = *(kernelRef1)
```

```scala
    println(subKernel1.~.myAlternative)
```

```scala
    println(subKernel1.~.email)
```