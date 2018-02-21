# In Swift 4, apple added new way to generate & parse JSON using the Codable protocol for iOS app.

## json string

`{`
    `"id": 2,`
    `"name": "An ice sculpture",`
    `"price": 12.50`
`}`
## Product Model
_`class Product: Codable {`_
    _`let id: Int`_
    _`let name: String`_
    _`let price: Double`_
_`}`_

## Swift 4 Parsing code
_`let jsonData = jsonString.data(using: .utf8)!`_
_`if let product = try? JSONDecoder().decode(Product.self, from: jsonData) {`_
    _`dump(product)`_
_`}`_