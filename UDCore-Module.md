The `UDCore` module is part of the Unreal Directive Toolkit, providing various utilities and functionalities to enhance the Unreal Engine experience. This module includes several function libraries that can be used for string manipulation, text manipulation, and utility functions.

## Table of Contents
- [Function Libraries](#function-libraries)
  - [UDCoreFunctionLibrary](#udcorefunctionlibrary)

## Function Libraries

### UDCoreFunctionLibrary

The `UDCoreFunctionLibrary` provides a set of utility functions that can be used in blueprints for various purposes such as retrieving derived classes, string manipulation, and text manipulation.

#### Methods

- **GetChildClasses**
  ```cpp
  static void GetChildClasses(const UClass* BaseClass, bool bRecursive, TArray<UClass*>& DerivedClasses);
  ```
  Returns a list of actor classes that are derived from the given base class.

- **ContainsLetters**
  ```cpp
  static bool ContainsLetters(FString String);
  ```
  Detects if the provided string contains any letters.

- **ContainsNumbers**
  ```cpp
  static bool ContainsNumbers(FString String);
  ```
  Detects if the provided string contains any numbers.

- **ContainsSpaces**
  ```cpp
  static bool ContainsSpaces(FString String);
  ```
  Detects if the provided string contains any spaces.

- **ContainsSpecialCharacters**
  ```cpp
  static bool ContainsSpecialCharacters(FString String);
  ```
  Detects if the provided string contains any special characters.

- **FilterCharacters**
  ```cpp
  static FString FilterCharacters(FString String, bool bLetters, bool bNumbers, bool bSpecialCharacters, bool bSpaces);
  ```
  Filters out character types from the string based on the provided options.

- **SortStringArray**
  ```cpp
  static TArray<FString> SortStringArray(TArray<FString> StringArray);
  ```
  Sorts a string array alphabetically.

- **IsNotEmpty**
  ```cpp
  static bool IsNotEmpty(const FText& Text);
  ```
  Checks if the provided text is not empty.