# General Application Architecture

## App Delegate
App Delegate serves two primary function. It first creates an entry point to your app, and then it a run loop that delivers input events to your app (kinda like main in C++/Java). You'll notice that the App Delegate class has a UIApplicationMain Attribute. An object with this attribute creates an application object (which is then responsible for managing the life cycle of the app)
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
* UIKit, Cocoa, and Cocoa Touch
    * Cocoa/Cocoa Touch is Apple's native API for OSX and iOS (they contain the Foundation & the Appkit/UIKit library.
    * So why are we importing CocoaTouch into our App? Apparently the Foundation library is already implicitly imported in every Swift App, but the UIKit isn't.
* Swift doesn't support namespacing :(
* Functions are first class citizens in swift like they are in javascript (Swift supports closures)
* Structs support inheritance
* Extensions
    * extensions add new functionality to an existing class, structure, enumeration, or protocol type, even if you don't have access to the source code itself!
    * Note that although this sounds similar to inheritance, it is much different. Say you want to modify some calss called Button that is apart of Apple's API. With inheritance, you could create a class called CustomButton and then only use CustomButton or you could simply extend Button and then use the Button class itself.

