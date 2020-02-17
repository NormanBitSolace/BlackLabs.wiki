# Data
[Source](https://github.com/NormanBitSolace/BlackLabs/blob/master/Sources/BlackLabs/Data.swift)
***

Decode `Data` with `let pet: pet = data.decode()`.
View `Data` as a string with `data.asString`

### `Codable` Models

Encode a model with `let data = pet.encode()`. You can optionally include a `isPretty` parameter to format the JSON. Model dates are automatically `iso8601` encoded.

View a model as JSON with `pet.jsonString`.
