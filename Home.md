In Swift 4, apple added new way to generate & parse JSON using the Codable protocol for iOS app.

{
    "id": 2,
    "name": "An ice sculpture",
    "price": 12.50
}

class Product: Codable {
    let id: Int
    let name: String
    let price: Double
}

let jsonData = jsonString.data(using: .utf8)!
let product = try! JSONDecoder().decode(Product.self, from: jsonData)
dump(product)