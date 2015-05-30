## Morphing Strategies

```scala
val contactKernel = singleton[Contact
   with (ContactRawPrinter or ContactPrettyPrinter)
   with (StandardOutputChannel or MemoryOutputChannel)]
var contact = contactKernel.!

contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA
```

```scala
var altNum: Int = 0
val morphStrategy = promote[contactKernel.Model](altNum)
```

```scala
println(s"There is ${morphStrategy.altsCount} alternatives")
```

```scala
contact = contact.remorph(morphStrategy)
contact.printContact()
```

```scala
altNum = 1
contact = contact.remorph
contact.printContact()
```
