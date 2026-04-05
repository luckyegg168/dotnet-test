# .NET Testing & Build — Knowledge Graph

> 此文件以 Mermaid 圖形描述 .NET 測試生態系統的元件關係和技術依賴。

## 1. 核心生態系統總覽

```mermaid
graph TB
    subgraph Platform["測試平台"]
        VSTest["VSTest (傳統)"]
        MTP["Microsoft.Testing.Platform (MTP)"]
    end

    subgraph Frameworks["測試框架"]
        MSTest["MSTest 3.8+"]
        xUnit["xUnit.net v3"]
        NUnit["NUnit 4.x"]
        TUnit["TUnit"]
        Fixie["Fixie"]
    end

    subgraph Assertions["斷言庫"]
        FA["Fluent Assertions"]
        Shouldly["Shouldly"]
        NFluent["NFluent"]
    end

    subgraph Mocking["Mock 框架"]
        Moq["Moq"]
        NSub["NSubstitute"]
        FIE["FakeItEasy"]
    end

    subgraph DataGen["測試資料"]
        Bogus["Bogus"]
        AutoFix["AutoFixture"]
    end

    subgraph Integration["整合測試"]
        WAF["WebApplicationFactory"]
        TC["Testcontainers"]
        WM["WireMock.Net"]
    end

    subgraph Quality["品質工具"]
        Coverlet["Coverlet / dotnet-coverage"]
        Stryker["Stryker.NET"]
        ArchUnit["ArchUnitNET"]
        Sonar["SonarQube"]
    end

    subgraph BDD["BDD"]
        Reqnroll["Reqnroll"]
        LightBDD["LightBDD"]
    end

    subgraph E2E["E2E / UI"]
        PW["Playwright"]
        Atata["Atata (Selenium)"]
    end

    MSTest --> VSTest & MTP
    xUnit --> VSTest & MTP
    NUnit --> VSTest & MTP
    TUnit --> MTP

    MSTest & xUnit & NUnit --> FA & Shouldly & NFluent
    MSTest & xUnit & NUnit --> Moq & NSub & FIE
    MSTest & xUnit & NUnit --> Bogus & AutoFix
    MSTest & xUnit & NUnit --> Coverlet
    MSTest & xUnit & NUnit --> Stryker
    MSTest & xUnit & NUnit --> ArchUnit

    Reqnroll --> MSTest & xUnit & NUnit
    LightBDD --> MSTest & xUnit & NUnit

    WAF --> xUnit & MSTest & NUnit
    TC --> xUnit & MSTest & NUnit
    WM --> xUnit & MSTest & NUnit
```

## 2. 測試類型層次

```mermaid
graph TD
    TestPyramid["測試策略"]
    TestPyramid --> Unit["單元測試<br/>(Unit Tests)"]
    TestPyramid --> Integ["整合測試<br/>(Integration Tests)"]
    TestPyramid --> E2E["端到端測試<br/>(E2E Tests)"]
    TestPyramid --> Perf["效能測試<br/>(Performance)"]
    TestPyramid --> Sec["安全測試<br/>(Security)"]

    Unit --> UnitTools["MSTest / xUnit / NUnit<br/>Moq / NSubstitute / FakeItEasy<br/>Fluent Assertions / Shouldly<br/>AutoFixture / Bogus"]
    Integ --> IntegTools["WebApplicationFactory<br/>Testcontainers<br/>WireMock.Net<br/>EfCore.TestSupport"]
    E2E --> E2ETools["Playwright (.NET)<br/>Atata (Selenium)<br/>PuppeteerSharp"]
    Perf --> PerfTools["BenchmarkDotNet<br/>NBench"]
    Sec --> SecTools["SonarQube<br/>Snyk<br/>dotnet list --vulnerable<br/>PVS-Studio"]
```

## 3. MSTest SDK 依賴樹

```mermaid
graph LR
    SDK["MSTest.Sdk/4.1.0"]
    SDK --> MSTestPkg["MSTest (metapackage)"]
    MSTestPkg --> TestFx["MSTest.TestFramework"]
    MSTestPkg --> Adapter["MSTest.TestAdapter"]
    MSTestPkg --> Analyzers["MSTest.Analyzers"]
    MSTestPkg --> TRX["TrxReport Extension"]
    MSTestPkg --> CovExt["CodeCoverage Extension"]
    SDK --> MTPRef["Microsoft.Testing.Platform"]
```

## 4. Mock 策略決策樹

```mermaid
graph TD
    Start["需要模擬依賴?"] -->|是| WhatType["依賴類型?"]
    WhatType -->|介面/虛方法| MockLib["選擇 Mock 庫"]
    WhatType -->|HttpClient| HttpMock["mockhttp /<br/>Moq.Contrib.HttpClient"]
    WhatType -->|SMTP| SmtpMock["netDumbster"]
    WhatType -->|REST API| ApiMock["WireMock.Net /<br/>Stubbery"]
    WhatType -->|資料庫| DbMock["Testcontainers /<br/>InMemoryDatabase"]

    MockLib -->|最流行| Moq2["Moq"]
    MockLib -->|更好的語法| NSub2["NSubstitute"]
    MockLib -->|嚴格驗證| FIE2["FakeItEasy"]
    MockLib -->|商業支援| JM["JustMock [$]"]
```

## 5. CI/CD Pipeline 流程

```mermaid
graph LR
    Push["Git Push"] --> Restore["dotnet restore"]
    Restore --> Build["dotnet build -c Release"]
    Build --> UnitTest["dotnet test<br/>--filter Category=Unit"]
    UnitTest --> Coverage["收集 Code Coverage"]
    Coverage --> IntegTest["dotnet test<br/>--filter Category=Integration"]
    IntegTest --> Mutation["dotnet stryker"]
    Mutation --> SecScan["dotnet list --vulnerable<br/>SonarQube 掃描"]
    SecScan --> Publish["dotnet publish"]
    Publish --> Deploy["部署"]

    Coverage -->|報告| CovReport["Codecov /<br/>ReportGenerator"]
    UnitTest -->|報告| TRX["TRX / JUnit XML"]
```

## 6. 測試術語關係

```mermaid
graph TD
    Fake["Fake (假物件)<br/>泛稱所有非真實物件"]
    Fake --> Stub["Stub (樁)<br/>提供預設回傳值<br/>用於控制測試環境"]
    Fake --> Mock["Mock (模擬)<br/>記錄互動行為<br/>用於驗證呼叫"]
    Fake --> Dummy["Dummy (假人)<br/>佔位用<br/>不被實際使用"]
    Fake --> Spy["Spy (間諜)<br/>包裝真實物件<br/>記錄額外資訊"]

    Moq3["Moq / NSubstitute<br/>FakeItEasy"] -.->|實作| Stub & Mock
    Bogus3["Bogus / AutoFixture"] -.->|生成| Dummy
```

## 7. 框架選型決策

```mermaid
graph TD
    Q1["新專案?"] -->|是| Q2["Microsoft 生態系優先?"]
    Q1 -->|既有專案| Keep["維持現有框架"]
    Q2 -->|是| MST["✅ MSTest + MSTest.Sdk"]
    Q2 -->|社區偏好| Q3["需要 DI?"]
    Q3 -->|是| XU["✅ xUnit + DI 擴充"]
    Q3 -->|不需要| Q4["NUnit 經驗?"]
    Q4 -->|是| NU["✅ NUnit"]
    Q4 -->|否| XU

    MST --> AddOns["+ Fluent Assertions<br/>+ Moq 或 NSubstitute<br/>+ Bogus<br/>+ Coverlet"]
    XU --> AddOns
    NU --> AddOns
```

## 8. 覆蓋率工具鏈

```mermaid
graph LR
    Test["dotnet test"] -->|收集器| Collector["coverlet.collector /<br/>dotnet-coverage /<br/>AltCover"]
    Collector -->|格式| Format["Cobertura XML /<br/>.coverage /<br/>OpenCover"]
    Format -->|視覺化| Viz["ReportGenerator (HTML)<br/>FineCodeCoverage (VS)<br/>Coverage Gutters (VSCode)<br/>Rider 內建"]
    Format -->|CI 整合| CI["Codecov<br/>Coveralls<br/>Azure DevOps"]
    Format -->|品質閘門| Gate["最低 80% 門檻"]
```
