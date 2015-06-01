## Delegating and Sharing

trait ContactData {
  val firstName: String
  val lastName: String
  val male: Boolean
  val email: String
  val nationality: Locale
}

case class ContactConfig(firstName: String,
                          lastName: String,
                          male: Boolean,
                          email: String,
                          nationality: Locale) extends ContactData

@fragment
trait Contact extends Delegate[ContactData] {
  // some calculated fields could be added here, like:
  lazy val female = !male
}
