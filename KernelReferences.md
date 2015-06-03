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
val subKernel = *(kernelRef1)
```

```scala
println(subKernel.~.myAlternative)
```

```scala
println(subKernel.~.email)
```