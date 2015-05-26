## Modelling Simple Entity

```scala
@fragment
trait Contact {
   var firstName: String = _
   var lastName: String = _
   var male: Boolean = _
   var nationality: Locale = _
}
```

```scala
val contact = singleton[Contact].!
```

```scala
val contact = singleton[Contact].~
```

```scala
contact.firstName = "Pepa"
contact.lastName = "Novák"
contact.male = true
contact.nationality = Locale.CANADA

println(s"${contact.firstName} ${contact.lastName} ${contact.nationality} ${contact.male}")
```