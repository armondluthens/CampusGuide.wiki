# General Application Architecture

## App Delegate
## Views
## View Controller
## Data Model
## Navigation

# Uploading to iPhone

# Swift Notes
Swift is a multi-paradigm language. It has very many similarities to Java/C++. It mainly supports OOP and generic programming. 

Here is a list of concepts that may be unfamiliar

* Reference and value types and the Mutating keyword
    * So, all types in Swift either are a reference or a value type. Value types are types that keep a unique copy of its own data for each instance. Examples of value types are struct, emun, tuple, and primitive values. Reference types do not keep a unique copy of its data. Rather each reference points to its data. Example of a reference a reference type is a class.
    * here is a great reference explaining the difference between the two types: [Value Types VS. Reference Types](https://www.raywenderlich.com/112027/reference-value-types-in-swift-part-1)
    * The mutating keyword means that we can change the underlying object (if it's value type...we do not need to worry about it if it's a reference type). The mutating keyword is most often used in structs.

* Swift protocols == Java interfaces EXCEPT FOR
    * protocols can specify properties to implement
    * you can combine protocols at any point with the protocol<> keyword
    * protocols need to deal with value/reference through the use of the mutating keyword 

* Including Objective C libraries: [Objective C bridging header](http://www.ios-blog.co.uk/tutorials/objective-c/how-to-create-an-objective-c-bridging-header/)