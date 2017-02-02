Welcome to the MVC-MVVM-simplified wiki!

`import Foundation`
`import UIKit`

`class PersonModel : NSObject {`
    `var firstName : String`
    `var lastName : String`
    
    `init(firstName : String, lastName : String) {`
        `self.firstName = firstName`
        `self.lastName = lastName`
    `}`
`}`

`class PersonViewModel : NSObject {`
    `var personName : String`
    
    `init(withPerson person : PersonModel) {`
        `self.personName = person.firstName + person.lastName`
    `}`
`}`

`class PersonView : UIView {`
    `@IBOutlet var personLabel : UILabel!`
    
    `override init(frame: CGRect) {`
        `super.init(frame: frame)`
    `}`
    
    `required init?(coder aDecoder: NSCoder) {`
        `fatalError("init(coder:) has not been implemented")`
    `}`
`}`

`class PersonController : UIViewController {`
    
    `let person = PersonModel(firstName: "John", lastName: "Cena")`
    
    `override func viewDidLoad() {`
        `let personView = PersonView()`
        `personView.personLabel.text = person.firstName + person.lastName`
    `}`
    
    `required init?(coder aDecoder: NSCoder) {`
        `fatalError("init(coder:) has not been implemented")`
    `}`
`}`
