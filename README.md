# C# console exercises

An early console project that uses a fictional café to practice branching. The prompts explore how the same input can lead to different responses depending on the comparison used.

![Read → Compare → Respond](docs/workflow.svg)

## Run locally

The [project file](Conditions.csproj) targets the legacy .NET 5 runtime. Use an isolated development environment with the matching SDK and runtime.

```bash
git clone https://github.com/Sam4d/touhou.git
cd touhou
dotnet run --project Conditions.csproj
```

Enter a number at the first prompt. Compare separate runs with `4`, `5` and `6` to exercise the three price branches. The [source](Program.cs) converts input directly, so a nonnumeric answer at a numeric prompt can stop the program.

This is an early exercise with informal dialogue. [License](LICENSE)
