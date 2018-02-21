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

## When Key and Property not same
`let jsonString = """`
`{`
    `"p_id": 2,`
    `"p_name": "An ice sculpture",`
    `"p_price": 12.50`
`}`
`"""`

`class Product: Codable {`
    `let id: Int`
    `let name: String`
    `let price: Double`
    
    `enum CodingKeys: String, CodingKey {`
        `case id = "p_id"`
        `case name = "p_name"`
        `case price = "p_price"`
    `}`
`}`

`let jsonData = jsonString.data(using: .utf8)!`

`if let product = try? JSONDecoder().decode(Product.self, from: jsonData) {`
    `dump(product)`
`}`