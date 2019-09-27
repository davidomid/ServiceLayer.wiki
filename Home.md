# This documentation is for ServiceLayer 2.0.0, being released in late 2019

**This documentation covers ServiceLayer Version 2+. Previous versions are no longer supported.**


## What's ServiceLayer? 
ServiceLayer is a powerful C# library for developing SOLID services with consistent error handling. 

This library allows you to implement [the service layer design pattern](https://martinfowler.com/eaaCatalog/serviceLayer.html) extremely easily, by removing all of the pitfalls and antipatterns which many developers encounter when implementing it.

If you find yourself using a service layer architecture in C#, this is the perfect library for you. If you're not using this design pattern, you should still consider using this library. 

## What's the service layer design pattern?
In a nutshell, the [the service layer design pattern](https://martinfowler.com/eaaCatalog/serviceLayer.html) is commonly used in the following scenarios:

- When you have code that needs to be re-used by multiple clients.
- When you want to centralise duplicated business logic.
- When you have third party libraries that you have limited licenses for.
- When you have third parties which need an integration point into your system.

## How can ServiceLayer help me?  
ServiceLayer can dramatically simplify your error handling logic across your services and allow you to write code in a truly SOLID way, without any leaky abstractions or additional complexity.

It alleviates considerable problems which may developers face when writing logic for services and their consumers such as:

- Implementing a lot of ugly try-catch blocks for handling various exception types, like this [insert link here].
- Having to create lots of custom exception classes, like this [insert link here to example].
- Needing to create lot of custom "result" classes which wrap some form of result type, error details and data, like this [insert link here].
- Accidentally coupling your service logic to your hosting logic, like this [insert link here].
- Possible ambiguity between success and failure, like this [insert link here].
- Requiring knowledge of the internal workings of a concrete implementation of services you're consuming, like this [insert link here].


## Supported platforms and frameworks
ServiceLayer targets .NET Standard 1.0 and .NET Standard 2.0, which makes it compatible with the following platforms and frameworks: 

- .NET Core 1.0+
- .NET Framework 4.5+
- Mono 4.6+
- Xamarin.iOS 10.0+
- Xamarin.Mac 3.0+
- Xamarin.Android 7.0+
- Universal Windows Platform 10.0+
- Unity 2018.1+