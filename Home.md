# JevDotNet wiki

JevDotNet maps answers from the TypeSafe AI Jev API into a C# result object that you define. It supports Choice, Score, and Noul questions.

Start with **[Building the return object](Building-the-return-object)**. It walks through the attributes, enum criteria, property types, and a complete example.

## Guides

- [Building the return object](Building-the-return-object) — design your result class and call EvaluateAsync<T>().
- [Jev Choice](Jev-Choice) — define named options, descriptions, confidence, and probabilities.
- [Jev Score](Jev-Score) — define an ordered rubric and interpret numeric scores.
- [Jev Noul](Jev-Noul) — ask yes/no questions and choose a probability threshold.
- [Question types and result shapes](Question-types-and-result-shapes) — compare the supported C# property types.
- [Troubleshooting return objects](Troubleshooting-return-objects) — fix validation and mapping errors.

Install from [NuGet](https://www.nuget.org/packages/JevDotNet) with `dotnet add package JevDotNet`. JevDotNet targets .NET 8 or later. See the [repository README](https://github.com/rwjdk/jev-dotnet#readme) for a short quick start and [TypeSafe AI documentation](https://docs.typesafe.ai/introduction) for the underlying API.
