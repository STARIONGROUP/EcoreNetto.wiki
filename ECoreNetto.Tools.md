## Introduction

**ECoreNetto Tools** is a commandline application used to process an Ecore model and generate a report on the contents of that model. The application is distributed as an executable via the Releases as well as a dotnet tool available from https://nuget.org.

## Installation

### Windows 64 bit

- Download the executable from the latest [release](https://github.com/STARIONGROUP/EcoreNetto/releases). The filename is `ECoreNetto.Tools.exe`
- Verify that the hash is the same as is documented on the release notes
  - Open a Power-Shell console
  - Execute the `Get-FileHash` providing the path the downloaded file `ECoreNetto.Tools.exe`

### Dotnet tool

```
dotnet tool install --global ecoretools
```

or

```
dotnet tool install --global ECoreNetto.Tools --version 0.1.0
```

## How To

Currently `ecoretools` can generate 1 report. This is an excel spreadsheet that contains a list of all classes, their attributes and documentation.

The application supports the following commandline options:

| option          | shorthand | description | default | 
| --------------- | --------- | -------------------------- | ------- | 
| --no-logo       |           | Suppresses the logo        | false |
| --input-model   | -i        | The path to the ecore file | model.ecore |
| --output-report | -o        | The path to the tabular report file. The extension is required to be .xlsx | tabular-report.xlsx | 
| --help          | -?        | shows help information     | false |

windows executable:
```
ECoreNetto.Tools.exe -? 
ECoreNetto.Tools.exe --input-model <path-to-ecore-model> --output-report <path-to-output-report.xlsx>
```

dotnet tool:
```
ecoretools -?
ecoretools --input-model <path-to-ecore-model> --output-report <path-to-output-report.xlsx>
```

Open the file and inspect the contents.