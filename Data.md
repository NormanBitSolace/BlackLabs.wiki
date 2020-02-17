# Data
[Source](https://github.com/NormanBitSolace/BlackLabs/blob/master/Sources/BlackLabs/Data.swift)
***

Swift Package that makes working with REST models simple. Decoding and encoding is handled for models than implement `Codable`. To use in Xcode 11+:
1. Choose **File->Swift Packages->Add Dependency...**
1. Enter: https://github.com/NormanBitSolace/BlackLabsData.
1. Add `import BlackLabsData` to any files using these API.

## REST Usage

Given a model Pet:

```
struct Pet: Codable {
    let id: Int?
    let name: String
}
```

A Pet REST service that handles errors, failable model init methods, multiple calls in parallel, decoding, etc. can easily be created as shown:

```
class PetService: DataService<Pet> {
    init() {
        let base = "https://my-json-server.typicode.com/nbasham/pet_database"
        let path = "pets"
        super.init(base: base, path: path)
    }
}
```

### GET one `Pet`

```
let service = PetService()
service.get(id: 0) { pet in
      print(pet)
}
```

### GET all `Pet`s

```
service.get { pets in
      print(pets)
}
```

### GET multiple in parallel

Fetches N `ids` and returns when all are complete (uses `DispatchGroup`).

```
service.get(ids: [0, -1]) { pets in
      print(pets?.count) // 1 because -1 is an invalid id
}
```

### POST

```
let model = Model(id: nil, name: "Bob")
service.create(model: model) { pet in
      print(pet) // Pet(id: Optional(1), name: "Bob")
}
```

### PUT

```
service.update(id: id, model: updatedPet) { _ in
      print("Update complete")
}
```
If server returns updated object (this behavior is unspecified by REST conventions):

```
service.update(id: id, model: updatedPet) { pet in
      print(pet) // Updated model
}
```

### DELETE

```
service.delete(id: id) {
      print("Delete complete")
}
```

## Assumptions

1. It is assumed routing URL's follow this pattern.
```
    GET     pets : Get all devices
    POST    pets : Create a new device

    GET     pets/{id} : Get the device information identified by "id"
    PUT     pets/{id} : Update the device information identified by "id"
    DELETE  pets/{id} : Delete device by "id"
```

2. All errors creating models are filtered out from return values. If an app needs to bubble errors up, RestHelper.swift can be modified to recieve `Result<Model, NetWorkError>` instead of `Model` - the underlying code uses `Result` so it just a matter of bubbling it up.


## Utility methods

### URL

`URL`s are extended to GET, POST, PUT, and DELETE. You can call these methods directly but using `RestHelper` will take care of the model encoding and decoding. The easiest way to make REST calls is to extend `DataService` as shown above.

Get an image from URL (call back on Main Thread).

```
url.getImage { image in
    if let image = image {
        imageView.image = image
    } else {
        imageView.image = UIImage(named: "ImageNotFound")
    }
}
```

Get a `Codable` model from URL.

```
url.getModel(type: Pet.self) { pet in
    print(pet)
}
```

Get N models from from a list of `URL`s in parallel, return when all model requests are completed.

```
let url1 = "http://localhost:3000/pets/100"
let url2 = "http://localhost:3000/pets/200"
let url3 = "http://localhost:3000/pets/300"
[url1, url2, url3].get { data in
    let pets: [Pet] = data.compactMap { $0.decode() }
    print(pets)
}
```

### URLSession

Use `URLSession.shared.runTask` instead of `URLSession.shared.dataTask` when using `Result<Data, NetworkError>`. This will handle error checking, allow for logging, and handle `Codable`. You also don't have to remember to run `task.resume()` ;-). 

```
let req = URLRequest.createGet(url: self)
URLSession.shared.runTask(with: req) { result in
    switch result {
    case .success(let data):
        completion(data)
    case .failure(let err):
        completion(err)
    }
}
```

Turn on logging with `URLSession.shared.log()` to see information about network requests and responses. Turn logging off with `URLSession.shared.log(false)`. Example output:
```
    POST 
    http://localhost:3000/pets
    headers: ["Content-Type": "application/json"]
    Success {
      "name": "Dawn",
      "id": 1
    }
```

### Data

Decode `Data` with `let pet: pet = data.decode()`.
View `Data` as a string with `data.asString`

### `Codable` Models

Encode a model with `let data = pet.encode()`. You can optionally include a `isPretty` parameter to format the JSON. Model dates are automatically `iso8601` encoded.

View a model as JSON with `pet.jsonString`.

### RestPath

Create REST URL paths with `let path = RestPath("pets", 0)`. URL has a variant init extension that allows for N RestPath parameters e.g.

```
    let base = "http://localhost:3000"
    let url = URL(base: base, RestPath("vets", 0), RestPath("pets"))
    print(url.absoluteString) // http://localhost:3000/vets/0/pets
```

### Result

Decode a `Result`s `Data` when successful with `let pet: Pet = result.decode()`.

### URLRequest & URLResponse

Get method, url, and header infor from `URLRequest` with `print(req.info)`.

Get REST `URLRequest` with methods `createGet`, `createPost`, `createPut`, and `createDelete`.

Get the status code from a `URLResponse` with `let statusCode = resp.statusCode`.

## Unit Tests

In terminal:
1. cd $PROJECT/Tests/
1. json-server --watch db.json
1. Run unit tests in Xcode

JSON Server is a node pakage, [info](https://itnext.io/using-json-server-to-create-a-restful-server-in-5-seconds-78b85ccf832b) on Node installation.
