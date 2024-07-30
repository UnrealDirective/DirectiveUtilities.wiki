The `UDCoreEditor` module is part of the Unreal Directive Toolkit, providing various utilities and functionalities to enhance the Unreal Engine editor experience. This module includes several subsystems and function libraries that can be used to manipulate actors, static meshes, and textures within the editor.

## Table of Contents
- [Subsystems](#subsystems)
  - [UDCoreEditorActorSubsystem](#udcoreeditoractorsubsystem)
- [Function Libraries](#function-libraries)
  - [UDCoreFunctionLibrary](#udcorefunctionlibrary)

## Subsystems

### UDCoreEditorActorSubsystem

The `UDCoreEditorActorSubsystem` provides various methods to retrieve and manipulate actors based on different criteria such as static meshes, textures, and names.

#### Methods

- **GetActorsByStaticMeshSoftReference**
  ```cpp
  void GetActorsByStaticMeshSoftReference(
      TArray<AActor*>& FoundActors,
      TSoftObjectPtr<UStaticMesh> StaticMesh,
      EUDSelectionMethod SelectionMethod = EUDSelectionMethod::World,
      EUDInclusivity Inclusivity = EUDInclusivity::Include);
  ```
  Returns a list of actors based on the provided Static Mesh soft reference and options.

- **GetActorsByStaticMeshName**
  ```cpp
  void GetActorsByStaticMeshName(
      TArray<AActor*>& FoundActors,
      FString StaticMeshName,
      EUDSelectionMethod SelectionMethod = EUDSelectionMethod::World,
      EUDInclusivity Inclusivity = EUDInclusivity::Include);
  ```
  Returns a list of actors based on the provided Static Mesh name and options.

- **GetActorsByTexture**
  ```cpp
  void GetActorsByTexture(
      TArray<AActor*>& FoundActors,
      UTexture2D* Texture,
      EUDSelectionMethod SelectionMethod = EUDSelectionMethod::World,
      EUDInclusivity Inclusivity = EUDInclusivity::Include);
  ```
  Returns a list of actors based on the provided texture reference and options.

- **GetActorsByTextureSoftReference**
  ```cpp
  void GetActorsByTextureSoftReference(
      TArray<AActor*>& FoundActors,
      TSoftObjectPtr<UTexture2D> Texture,
      EUDSelectionMethod SelectionMethod = EUDSelectionMethod::World,
      EUDInclusivity Inclusivity = EUDInclusivity::Include);
  ```
  Returns a list of actors based on the provided texture soft reference and options.

- **GetActorsByTextureName**
  ```cpp
  void GetActorsByTextureName(
      TArray<AActor*>& FoundActors,
      FString TextureName,
      EUDSelectionMethod SelectionMethod = EUDSelectionMethod::World,
      EUDInclusivity Inclusivity = EUDInclusivity::Include);
  ```
  Returns a list of actors based on the provided texture name and options.

- **GetInvalidActors**
  ```cpp
  void GetInvalidActors(TArray<AActor*>& FoundActors);
  ```
  Returns a list of invalid actors.

- **PushOverrideMaterialsToSource**
  ```cpp
  static void PushOverrideMaterialsToSource(UStaticMeshComponent* StaticMeshComponent);
  ```
  Pushes the overridden materials on the provided Static Mesh Component to the source Static Mesh.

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