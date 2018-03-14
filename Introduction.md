# Why Pring?

Pring makes it possible to make iOS App quickly with Swift.

The bottleneck of App development is to make REST API.Development of the REST API requires a lot of time-consuming work.

For example,
- Building a secure network
- Mapping to model
- Making Moc
- debug

Pring uses Firestore to solve it. The following sample code saves an Item in the DB with Pring.

```swift
let item: Item = Item()
item.name = "pring"
item.save()
```

If you make a new App,There is no need to build complicated REST APIs.It is possible to intuitively build a DB.

# Getting Started