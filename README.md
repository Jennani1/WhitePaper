### Sammanfattning

Företaget har problem med att buggar ofta når produktion vilket orsakar downtime och missnöjda kunder. För att lösa detta införs en automatiserad CI/CD pipeline med tester och quality gates. Lösningen gör att kod testas automatiskt innan den når produktion och minskar risken för fel.

### Företagsbeskrivning

Företaget heter PayFlow Systems och bygger en betalplattform för e-handel. De använder C#, MongoDB och kör sina tjänster i molnet.

### Problem

Företaget har problem med:
Buggar i produktion,
Manuell deployment,
Ingen tydlig testprocess,
Stressiga releaser

Detta leder till downtime och höga kostnader.

### Release pipeline

När kod utvecklas sker detta:

1.Kod skrivs av utvecklare
2.Kod pushas till GitHub
3.Automatisk build startar
4.Enhetstester körs
5.Integrationstester körs
6.Kod skickas till staging
7.Test i staging
8.Godkänd release → production

Detta minskar risken för buggar i produktion.

### Continuous Delivery vs Continuous Deployment
Continuous Delivery: kod är redo att släppas men kräver godkännande
Continuous Deployment: kod släpps automatiskt direkt

 Val: Continuous Delivery eftersom det är säkrare för företaget.

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v3

      - name: Setup .NET
        uses: actions/setup-dotnet@v3
        with:
          dotnet-version: 8.0

      - name: Build
        run: dotnet build

      - name: Test
        run: dotnet test
```
