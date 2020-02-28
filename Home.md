# This documentation is for ServiceLayer 2.0.0, being released in mid-2020

**This documentation covers ServiceLayer Version 2+. Previous versions are no longer supported.**


## What's ServiceLayer? 
ServiceLayer is a powerful C# library for developing SOLID services with consistent responses and error handling. 

When implementing a [service-oriented architecture (SOA)](https://en.wikipedia.org/wiki/Service-oriented_architecture), one of the goals is to create an application boundary with a layer of "services" which have a discrete set of operations and possible responses. This is to be treated as a black box by consumers, with clear separation from the hosting logic of your application. This is described by some people as the [the service layer design pattern](https://martinfowler.com/eaaCatalog/serviceLayer.html). 

ServiceLayer is designed to make implementing these services considerably easier.

## How can ServiceLayer help me?  
ServiceLayer can dramatically simplify your response and error handling logic across your services and allow you to write code in a truly SOLID way, without any leaky abstractions or additional complexity.

It alleviates considerable problems which may developers face when writing logic for services and their consumers such as:

- Accidentally coupling your business logic to your hosting logic, like this [insert link here].
- Implementing a lot of ugly try-catch blocks for handling various exception types, like this [insert link here].
- Having to create lots of custom exception classes, like this [insert link here to example].
- Needing to create lot of custom "result" classes which wrap some form of result type, error details and data, like this [insert link here].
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