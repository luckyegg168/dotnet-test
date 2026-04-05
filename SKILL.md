# .NET Testing & Build Skill

> 完整的 .NET 測試與建置技能指南，涵蓋 MSTest、xUnit、NUnit、Mocking、BDD、Code Coverage、CI/CD 整合等全面技術知識。以 C# 為主要語言。

## Metadata

- **Skill Name**: dotnet-testing-build
- **Version**: 1.0.0
- **Language**: C# (.NET 8/9/10)
- **Category**: Testing & Quality Assurance
- **Trigger Keywords**: `dotnet test`, `unit test`, `integration test`, `MSTest`, `xUnit`, `NUnit`, `mocking`, `code coverage`, `TDD`, `BDD`, `.NET build`, `C# test`, `test automation`, `Fluent Assertions`, `Moq`, `Testcontainers`, `mutation testing`

---

## 1. 測試框架概覽 (Test Frameworks Overview)

### 1.1 三大主流框架 (The Big Three)

| 特性 | MSTest | xUnit.net | NUnit |
|------|--------|-----------|-------|
| 維護者 | Microsoft | .NET Foundation | .NET Foundation |
| 最新版本 | 3.8+ / 4.1 SDK | v3 | 4.x |
| 測試平台 | VSTest + MTP | VSTest + MTP | VSTest + MTP |
| 平行測試 | `[assembly: Parallelize]` | 預設平行 | `[Parallelizable]` |
| 資料驅動 | `[DataRow]`, `[DynamicData]` | `[InlineData]`, `[Theory]` | `[TestCase]`, `[TestCaseSource]` |
| DI 支援 | 手動 | Xunit.DependencyInjection | 手動 |
| Native AOT | ✅ | ✅ (v3) | ✅ |
| GitHub | microsoft/testfx | xunit/xunit | nunit/nunit |

### 1.2 其他框架

- **[Fixie](https://github.com/fixie/fixie)** — 低儀式感、高度自訂，類似 xUnit/NUnit 但更簡潔
- **[TUnit](https://thomhurst.github.io/TUnit/)** — 完全基於 Microsoft.Testing.Platform (MTP)，不支援 VSTest
- **[Expecto](https://github.com/haf/expecto)** — F# 專用，tests-as-values 模型
- **[LightBDD](https://github.com/LightBDD/LightBDD)** — BDD 框架，易讀易追蹤

---

## 2. 測試平台 (Test Platforms)

### 2.1 VSTest vs Microsoft.Testing.Platform (MTP)

```
VSTest (傳統)                    MTP (新一代)
├── vstest.console.exe           ├── 內建於測試專案
├── dotnet test                  ├── 直接執行測試程式
├── 較成熟的生態系               ├── 更快啟動時間
└── 廣泛 IDE 支援               └── 支援 Native AOT
```

### 2.2 遷移至 MTP

```xml
<!-- 在 .csproj 中啟用 MTP -->
<PropertyGroup>
  <TestingPlatformDotnetTestSupport>true</TestingPlatformDotnetTestSupport>
</PropertyGroup>
```

---

## 3. 快速開始 (Quick Start)

### 3.1 使用 MSTest.Sdk 建立專案 (推薦)

```xml
<!-- MyTests.csproj -->
<Project Sdk="MSTest.Sdk/4.1.0">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
  </PropertyGroup>
</Project>
```

使用 `global.json` 統一版本管理：

```json
{
    "msbuild-sdks": {
        "MSTest.Sdk": "4.1.0"
    }
}
```

### 3.2 使用 NuGet 套件建立

```bash
# 建立解決方案
dotnet new sln -n MyApp

# 建立主專案
dotnet new classlib -n MyApp.Core
dotnet sln add MyApp.Core

# 建立 MSTest 測試專案
dotnet new mstest -n MyApp.Core.Tests
dotnet sln add MyApp.Core.Tests
cd MyApp.Core.Tests
dotnet add reference ../MyApp.Core

# 建立 xUnit 測試專案
dotnet new xunit -n MyApp.Core.XunitTests
dotnet sln add MyApp.Core.XunitTests

# 建立 NUnit 測試專案
dotnet new nunit -n MyApp.Core.NunitTests
dotnet sln add MyApp.Core.NunitTests
```

### 3.3 執行測試

```bash
# 執行所有測試
dotnet test

# 執行特定專案
dotnet test MyApp.Core.Tests

# 使用篩選器
dotnet test --filter "FullyQualifiedName~UnitTest"
dotnet test --filter "Category=Integration"

# 使用 MSBuild target
dotnet build -t:Test
msbuild /t:Test  # MSTest 3.8+ / MTP 1.6+

# 列出測試 (含篩選)
dotnet test --list-tests
dotnet test --list-tests --filter "Category=Unit"

# 產生 TRX 報告
dotnet test --logger "trx;LogFileName=results.trx"

# MTP 模式下
dotnet run -- --report-trx --report-trx-filename test.trx
```

---

## 4. MSTest 深入指南

### 4.1 基本測試結構

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;

[TestClass]
public sealed class CalculatorTests
{
    [TestMethod]
    public void Add_TwoPositiveNumbers_ReturnsSum()
    {
        // Arrange
        var calculator = new Calculator();

        // Act
        var result = calculator.Add(2, 3);

        // Assert
        Assert.AreEqual(5, result);
    }

    [TestMethod]
    [ExpectedException(typeof(DivideByZeroException))]
    public void Divide_ByZero_ThrowsException()
    {
        var calculator = new Calculator();
        calculator.Divide(10, 0);
    }
}
```

### 4.2 MSTest 3.8 新功能

#### 改進的 Exception 斷言

```csharp
[TestClass]
public sealed class ExceptionTests
{
    [TestMethod]
    public void TestThrows()
    {
        // 允許衍生例外
        Assert.Throws<OperationCanceledException>(
            () => throw new TaskCanceledException());

        // 精確匹配例外類型
        Assert.ThrowsExactly<InvalidOperationException>(
            () => throw new InvalidOperationException());
    }

    [TestMethod]
    public async Task TestThrowsAsync()
    {
        await Assert.ThrowsAsync<HttpRequestException>(
            async () => await SomeAsyncMethod());
    }

    [TestMethod]
    public void TestThrowsWithMessageBuilder()
    {
        Assert.ThrowsExactly<InvalidOperationException>(
            () => throw new ArgumentException("wrong"),
            messageBuilder: ex => ex is null
                ? "Expected exception but none thrown."
                : $"Expected InvalidOperationException, got {ex.GetType().Name}: {ex.Message}");
    }
}
```

#### 集合斷言

```csharp
[TestMethod]
public void CollectionAssertions()
{
    var items = new List<int> { 1, 2, 3 };

    Assert.HasCount(3, items);
    Assert.IsNotEmpty(items);

    var single = Assert.ContainsSingle(new[] { 42 });
    Assert.AreEqual(42, single);

    Assert.IsEmpty(Array.Empty<string>());
}
```

#### 資料驅動測試 (Data-Driven Tests)

```csharp
[TestClass]
public sealed class DataDrivenTests
{
    // DataRow 基本用法
    [TestMethod]
    [DataRow(2, 5, 10)]
    [DataRow(3, 4, 12)]
    [DataRow(0, 100, 0)]
    public void Multiply_TwoNumbers_ReturnsProduct(int a, int b, int expected)
    {
        Assert.AreEqual(expected, a * b);
    }

    // 泛型參數化測試 (MSTest 3.8+)
    [TestMethod]
    [DataRow(2, 5, 10)]
    [DataRow(2.0d, 5.0d, 10.0d)]
    public void Multiply_Generic<T>(T a, T b, T expected)
        where T : IMultiplyOperators<T, T, T>
    {
        Assert.AreEqual(expected, a * b);
    }

    // DynamicData 自動偵測型別 (MSTest 3.8+)
    [TestMethod]
    [DynamicData(nameof(TestData))]
    public void Add_DynamicData(int a, int b, int expected)
    {
        Assert.AreEqual(expected, a + b);
    }

    public static IEnumerable<object[]> TestData =>
    [
        [1, 2, 3],
        [10, 20, 30],
    ];

    // 忽略特定 DataRow (MSTest 3.8+)
    [TestMethod]
    [DataRow(1)]
    [DataRow(2, IgnoreMessage = "Known issue #123")]
    [DataRow(3)]
    public void TestWithIgnoredRow(int value)
    {
        Assert.AreNotEqual(0, value);
    }

    // TestDataRow<T> 容器 (MSTest 3.8+)
    [TestMethod]
    [DynamicData(nameof(GetTypedData))]
    public void TypedDataRow(int a, int b, int sum)
    {
        Assert.AreEqual(sum, a + b);
    }

    private static IEnumerable<TestDataRow<(int A, int B, int Sum)>> GetTypedData()
    {
        yield return new((1, 2, 3));
        yield return new((5, 5, 10)) { DisplayName = "五加五" };
        yield return new((0, 0, 1)) { IgnoreMessage = "故意跳過" };
    }
}
```

#### 重試不穩定測試 (Retry Flaky Tests)

```csharp
[TestClass]
public sealed class FlakyTests
{
    [TestMethod]
    [Retry(3, MillisecondsDelayBetweenRetries = 100,
           BackoffType = DelayBackoffType.Constant)]
    public void TestWithRetry()
    {
        // 最多重試3次，每次間隔100ms
        var result = ExternalServiceCall();
        Assert.IsTrue(result.Success);
    }

    [TestMethod]
    [Retry(5, MillisecondsDelayBetweenRetries = 200,
           BackoffType = DelayBackoffType.Exponential)]
    public void TestWithExponentialBackoff()
    {
        // 指數退避: 200ms, 400ms, 800ms, 1600ms, 3200ms
        var result = UnstableApiCall();
        Assert.IsNotNull(result);
    }
}
```

#### 條件測試 (Conditional Tests)

```csharp
[TestClass]
public sealed class ConditionalTests
{
    [TestMethod]
    [OSCondition(OperatingSystems.Windows)]
    public void WindowsOnly_RegistryAccess()
    {
        // 僅在 Windows 上執行
    }

    [TestMethod]
    [OSCondition(OperatingSystems.Linux | OperatingSystems.OSX)]
    public void UnixOnly_FilePermissions()
    {
        // 僅在 Linux/macOS 上執行
    }

    [TestMethod]
    [OSCondition(ConditionMode.Exclude, OperatingSystems.Windows)]
    public void AllExceptWindows()
    {
        // 在所有非 Windows 平台上執行
    }
}
```

#### 分析器 (MSTestAnalysisMode)

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <!-- None | Default | Recommended | All -->
  <MSTestAnalysisMode>Recommended</MSTestAnalysisMode>
</PropertyGroup>
```

重要分析器規則：
- **MSTEST0038**: 勿對值類型使用 `Assert.AreSame` / `Assert.AreNotSame`
- **MSTEST0039**: 遷移至新的 Throws API (code fix 可用)
- **MSTEST0040**: 勿在 `async void` 中使用斷言

### 4.3 MSTest 生命週期

```csharp
[TestClass]
public sealed class LifecycleTests
{
    [ClassInitialize]
    public static void ClassSetup(TestContext context) { /* 類別初始化 */ }

    [ClassCleanup]
    public static void ClassTeardown() { /* 類別清理 */ }

    [TestInitialize]
    public void TestSetup() { /* 每個測試前 */ }

    [TestCleanup]
    public void TestTeardown() { /* 每個測試後 */ }

    [TestMethod]
    public void MyTest() { /* 測試邏輯 */ }
}
```

### 4.4 Enriched Metapackage (MSTest 3.8+)

```xml
<!-- 只需引用 MSTest，TRX + CodeCoverage 自動包含 -->
<ItemGroup>
  <PackageReference Include="MSTest" />
</ItemGroup>
<!-- 不再需要手動加入:
  Microsoft.Testing.Extensions.CodeCoverage
  Microsoft.Testing.Extensions.TrxReport
-->
```

---

## 5. xUnit.net 深入指南

### 5.1 基本結構

```csharp
using Xunit;

public class CalculatorTests
{
    [Fact]
    public void Add_TwoNumbers_ReturnsSum()
    {
        // Arrange
        var calc = new Calculator();

        // Act
        var result = calc.Add(2, 3);

        // Assert
        Assert.Equal(5, result);
    }

    [Theory]
    [InlineData(1, 2, 3)]
    [InlineData(-1, 1, 0)]
    [InlineData(0, 0, 0)]
    public void Add_MultipleInputs_ReturnsExpected(int a, int b, int expected)
    {
        var calc = new Calculator();
        Assert.Equal(expected, calc.Add(a, b));
    }
}
```

### 5.2 xUnit 常用擴充

```csharp
// DI 支援 (Xunit.DependencyInjection)
public class MyTests
{
    private readonly IMyService _service;

    public MyTests(IMyService service) => _service = service;

    [Fact]
    public void ServiceWorks() =>
        Assert.NotNull(_service.GetData());
}

// 組合式參數 (Xunit.Combinatorial)
[Theory, CombinatorialData]
public void AllCombinations(
    [CombinatorialValues("a", "b")] string s,
    [CombinatorialValues(1, 2, 3)] int n)
{
    Assert.NotNull(s);
    Assert.True(n > 0);
}

// 條件跳過 (Xunit.SkippableFact)
[SkippableFact]
public void ConditionalTest()
{
    Skip.IfNot(RuntimeInformation.IsOSPlatform(OSPlatform.Windows));
    // Windows-only test logic
}
```

---

## 6. NUnit 深入指南

### 6.1 基本結構

```csharp
using NUnit.Framework;

[TestFixture]
public class CalculatorTests
{
    private Calculator _calc = null!;

    [SetUp]
    public void Setup() => _calc = new Calculator();

    [Test]
    public void Add_ReturnsSum()
    {
        Assert.That(_calc.Add(2, 3), Is.EqualTo(5));
    }

    [TestCase(1, 2, ExpectedResult = 3)]
    [TestCase(-1, 1, ExpectedResult = 0)]
    public int Add_Cases(int a, int b) => _calc.Add(a, b);

    [Test]
    public void Divide_ByZero_Throws()
    {
        Assert.That(() => _calc.Divide(1, 0),
            Throws.TypeOf<DivideByZeroException>());
    }
}
```

---

## 7. 斷言庫 (Assertion Libraries)

### 7.1 Fluent Assertions

```csharp
// 安裝: dotnet add package FluentAssertions
using FluentAssertions;

[Fact]
public void FluentAssertions_Examples()
{
    // 基本值
    var result = 42;
    result.Should().Be(42);
    result.Should().BeGreaterThan(0);

    // 字串
    "Hello World".Should().StartWith("Hello")
        .And.EndWith("World")
        .And.HaveLength(11);

    // 集合
    var list = new[] { 1, 2, 3 };
    list.Should().HaveCount(3)
        .And.Contain(2)
        .And.BeInAscendingOrder();

    // 物件
    var person = new Person("Alice", 30);
    person.Should().BeEquivalentTo(new { Name = "Alice", Age = 30 });

    // 例外
    var act = () => throw new InvalidOperationException("fail");
    act.Should().Throw<InvalidOperationException>()
        .WithMessage("fail");

    // 執行時間
    var action = () => Thread.Sleep(50);
    action.ExecutionTime().Should().BeLessThan(200.Milliseconds());
}
```

### 7.2 Shouldly

```csharp
// 安裝: dotnet add package Shouldly
using Shouldly;

[Fact]
public void Shouldly_Examples()
{
    var result = 42;
    result.ShouldBe(42);
    result.ShouldBeGreaterThan(0);

    "Hello".ShouldStartWith("He");

    var list = new[] { 1, 2, 3 };
    list.ShouldContain(2);
    list.ShouldNotBeEmpty();

    Should.Throw<DivideByZeroException>(() =>
    {
        var x = 1 / int.Parse("0");
    });
}
```

### 7.3 NFluent

```csharp
// 安裝: dotnet add package NFluent
using NFluent;

[Fact]
public void NFluent_Examples()
{
    Check.That(42).IsEqualTo(42);
    Check.That("hello").StartsWith("he");
    Check.That(new[] { 1, 2, 3 }).HasSize(3).And.Contains(2);
}
```

---

## 8. Mocking 框架

### 8.1 Moq (最流行)

```csharp
// 安裝: dotnet add package Moq
using Moq;

[Fact]
public void OrderService_ValidOrder_SavesSuccessfully()
{
    // Arrange
    var mockRepo = new Mock<IOrderRepository>();
    mockRepo.Setup(r => r.Save(It.IsAny<Order>()))
            .Returns(true);
    mockRepo.Setup(r => r.GetById(It.Is<int>(id => id > 0)))
            .Returns(new Order { Id = 1, Status = "Active" });

    var service = new OrderService(mockRepo.Object);

    // Act
    var result = service.PlaceOrder(new Order());

    // Assert
    Assert.True(result);
    mockRepo.Verify(r => r.Save(It.IsAny<Order>()), Times.Once);
}
```

### 8.2 NSubstitute

```csharp
// 安裝: dotnet add package NSubstitute
using NSubstitute;

[Fact]
public void WithNSubstitute()
{
    var repo = Substitute.For<IOrderRepository>();
    repo.Save(Arg.Any<Order>()).Returns(true);
    repo.GetById(Arg.Is<int>(id => id > 0))
        .Returns(new Order { Id = 1 });

    var service = new OrderService(repo);
    var result = service.PlaceOrder(new Order());

    Assert.True(result);
    repo.Received(1).Save(Arg.Any<Order>());
}
```

### 8.3 FakeItEasy

```csharp
// 安裝: dotnet add package FakeItEasy
using FakeItEasy;

[Fact]
public void WithFakeItEasy()
{
    var repo = A.Fake<IOrderRepository>();
    A.CallTo(() => repo.Save(A<Order>.Ignored)).Returns(true);

    var service = new OrderService(repo);
    var result = service.PlaceOrder(new Order());

    Assert.True(result);
    A.CallTo(() => repo.Save(A<Order>.Ignored))
        .MustHaveHappenedOnceExactly();
}
```

### 8.4 特定 Mock 工具

```csharp
// HttpClient Mock (mockhttp)
// 安裝: dotnet add package RichardSzalay.MockHttp
using RichardSzalay.MockHttp;

[Fact]
public async Task HttpClient_Mock()
{
    var mockHttp = new MockHttpMessageHandler();
    mockHttp.When("https://api.example.com/items")
            .Respond("application/json", "[{\"id\":1}]");

    var client = new HttpClient(mockHttp);
    var response = await client.GetStringAsync("https://api.example.com/items");

    Assert.Contains("id", response);
}
```

---

## 9. 測試資料生成 (Fake Data Generation)

### 9.1 Bogus

```csharp
// 安裝: dotnet add package Bogus
using Bogus;

[Fact]
public void GenerateFakeUsers()
{
    var faker = new Faker<User>()
        .RuleFor(u => u.Id, f => f.IndexFaker + 1)
        .RuleFor(u => u.Name, f => f.Person.FullName)
        .RuleFor(u => u.Email, f => f.Internet.Email())
        .RuleFor(u => u.CreatedAt, f => f.Date.Past(2))
        .RuleFor(u => u.IsActive, f => f.Random.Bool(0.8f));

    var users = faker.Generate(100);

    Assert.Equal(100, users.Count);
    Assert.All(users, u => Assert.False(string.IsNullOrEmpty(u.Name)));
}
```

### 9.2 AutoFixture

```csharp
// 安裝: dotnet add package AutoFixture
//        dotnet add package AutoFixture.Xunit2
using AutoFixture;
using AutoFixture.Xunit2;

public class AutoFixtureTests
{
    [Theory, AutoData]
    public void CreateUser_AutoData(string name, int age)
    {
        var user = new User { Name = name, Age = age };
        Assert.NotNull(user.Name);
        Assert.True(user.Age > 0);
    }

    // 搭配 Moq
    [Theory, AutoMoqData]
    public void Service_WithAutoMoq(
        [Frozen] Mock<IRepository> mockRepo,
        MyService sut)
    {
        mockRepo.Setup(r => r.Get(It.IsAny<int>()))
                .Returns(new Entity());

        var result = sut.Process(1);

        Assert.NotNull(result);
    }
}
```

---

## 10. 整合測試 (Integration Testing)

### 10.1 ASP.NET Core WebApplicationFactory

```csharp
// 安裝: dotnet add package Microsoft.AspNetCore.Mvc.Testing
using Microsoft.AspNetCore.Mvc.Testing;

public class ApiIntegrationTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public ApiIntegrationTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureServices(services =>
            {
                // 替換真實資料庫為 InMemory
                services.RemoveAll<DbContext>();
                services.AddDbContext<AppDbContext>(opt =>
                    opt.UseInMemoryDatabase("TestDb"));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task GetItems_ReturnsOk()
    {
        var response = await _client.GetAsync("/api/items");
        response.EnsureSuccessStatusCode();

        var content = await response.Content.ReadAsStringAsync();
        Assert.NotEmpty(content);
    }
}
```

### 10.2 Testcontainers

```csharp
// 安裝: dotnet add package Testcontainers
//        dotnet add package Testcontainers.MsSql
using Testcontainers.MsSql;

public class DatabaseTests : IAsyncLifetime
{
    private readonly MsSqlContainer _container = new MsSqlBuilder()
        .WithImage("mcr.microsoft.com/mssql/server:2022-latest")
        .Build();

    public async Task InitializeAsync() =>
        await _container.StartAsync();

    public async Task DisposeAsync() =>
        await _container.DisposeAsync();

    [Fact]
    public async Task Query_ReturnsData()
    {
        var connectionString = _container.GetConnectionString();
        await using var connection = new SqlConnection(connectionString);
        await connection.OpenAsync();

        await using var cmd = new SqlCommand(
            "SELECT 1 AS Value", connection);
        var result = await cmd.ExecuteScalarAsync();

        Assert.Equal(1, result);
    }
}

// PostgreSQL 版本
// 安裝: dotnet add package Testcontainers.PostgreSql
using Testcontainers.PostgreSql;

public class PostgresTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _container =
        new PostgreSqlBuilder().Build();

    public async Task InitializeAsync() =>
        await _container.StartAsync();

    public async Task DisposeAsync() =>
        await _container.DisposeAsync();

    [Fact]
    public async Task CanConnect()
    {
        var cs = _container.GetConnectionString();
        await using var conn = new NpgsqlConnection(cs);
        await conn.OpenAsync();
        Assert.Equal(System.Data.ConnectionState.Open, conn.State);
    }
}
```

### 10.3 WireMock.Net (HTTP API Stub)

```csharp
// 安裝: dotnet add package WireMock.Net
using WireMock.Server;
using WireMock.RequestBuilders;
using WireMock.ResponseBuilders;

public class ExternalApiTests : IDisposable
{
    private readonly WireMockServer _server;

    public ExternalApiTests()
    {
        _server = WireMockServer.Start();
        _server.Given(
            Request.Create().WithPath("/api/data").UsingGet()
        ).RespondWith(
            Response.Create()
                .WithStatusCode(200)
                .WithBody("{\"status\":\"ok\"}")
                .WithHeader("Content-Type", "application/json")
        );
    }

    [Fact]
    public async Task Client_CallsExternalApi()
    {
        var client = new HttpClient { BaseAddress = new Uri(_server.Url!) };
        var response = await client.GetStringAsync("/api/data");

        Assert.Contains("ok", response);
    }

    public void Dispose() => _server.Dispose();
}
```

---

## 11. BDD 行為驅動開發

### 11.1 Reqnroll (SpecFlow 的繼承者)

```gherkin
# Features/Calculator.feature
Feature: Calculator
  Scenario: Add two numbers
    Given the first number is 50
    And the second number is 70
    When the two numbers are added
    Then the result should be 120
```

```csharp
// Steps/CalculatorSteps.cs
using Reqnroll;

[Binding]
public class CalculatorSteps
{
    private int _first, _second, _result;

    [Given(@"the first number is (.*)")]
    public void GivenFirstNumber(int number) => _first = number;

    [Given(@"the second number is (.*)")]
    public void GivenSecondNumber(int number) => _second = number;

    [When(@"the two numbers are added")]
    public void WhenAdded() => _result = _first + _second;

    [Then(@"the result should be (.*)")]
    public void ThenResult(int expected) =>
        Assert.Equal(expected, _result);
}
```

### 11.2 BDTest

```csharp
using BDTest.Test;

public class OrderTests : BDTestBase
{
    [Fact]
    public void PlaceOrder_Succeeds()
    {
        Given(() => AnEmptyCart())
            .And(() => AProductIsAdded())
            .When(() => OrderIsPlaced())
            .Then(() => OrderConfirmationReceived())
            .BDTest();
    }
}
```

---

## 12. 程式碼覆蓋率 (Code Coverage)

### 12.1 收集覆蓋率

```bash
# 方法 1: .NET 內建 (推薦, MSTest 3.8+ 自動包含)
dotnet test --collect "Code Coverage"

# 方法 2: Coverlet
dotnet add package coverlet.collector
dotnet test --collect:"XPlat Code Coverage"

# 方法 3: dotnet-coverage 工具
dotnet tool install -g dotnet-coverage
dotnet-coverage collect dotnet test

# 產生 Cobertura 格式報告
dotnet test --collect:"XPlat Code Coverage" \
  -- DataCollectionRunSettings.DataCollectors.DataCollector.Configuration.Format=cobertura

# 合併多個覆蓋率報告
dotnet-coverage merge *.coverage --output merged.cobertura.xml --output-format cobertura
```

### 12.2 覆蓋率視覺化

```bash
# ReportGenerator CLI
dotnet tool install -g dotnet-reportgenerator-globaltool
reportgenerator \
  -reports:"**/coverage.cobertura.xml" \
  -targetdir:"coveragereport" \
  -reporttypes:Html
```

IDE 工具：
- **Visual Studio**: FineCodeCoverage 擴充 (免費)、Enterprise 內建、ReSharper + dotCover
- **Rider**: 內建覆蓋率支援
- **VS Code**: Coverage Gutters 擴充

### 12.3 覆蓋率目標

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <!-- Coverlet 門檻設定 -->
  <CollectCoverage>true</CollectCoverage>
  <Threshold>80</Threshold>
  <ThresholdType>line,branch,method</ThresholdType>
  <ThresholdStat>total</ThresholdStat>
</PropertyGroup>
```

---

## 13. 變異測試 (Mutation Testing)

### 13.1 Stryker.NET

```bash
# 安裝
dotnet tool install -g dotnet-stryker

# 執行
dotnet stryker

# 指定專案
dotnet stryker --project MyApp.Core.csproj --test-project MyApp.Core.Tests.csproj

# 設定門檻
dotnet stryker --threshold-high 90 --threshold-low 70 --threshold-break 60
```

```json
// stryker-config.json
{
  "stryker-config": {
    "project": "MyApp.Core.csproj",
    "test-projects": ["MyApp.Core.Tests.csproj"],
    "reporters": ["html", "progress"],
    "threshold-high": 90,
    "threshold-low": 70,
    "threshold-break": 60,
    "mutate": ["src/**/*.cs"],
    "ignore-mutations": ["string"],
    "concurrency": 4
  }
}
```

---

## 14. 隨機與模糊測試 (Random & Fuzzy Testing)

```csharp
// FsCheck (Property-Based Testing)
// 安裝: dotnet add package FsCheck.Xunit
using FsCheck;
using FsCheck.Xunit;

public class PropertyTests
{
    [Property]
    public bool Reverse_TwiceIsOriginal(int[] arr)
    {
        var reversed = arr.Reverse().Reverse();
        return arr.SequenceEqual(reversed);
    }

    [Property]
    public Property Add_IsCommutative(int a, int b)
    {
        return (a + b == b + a).ToProperty();
    }
}

// CsCheck
// 安裝: dotnet add package CsCheck
using CsCheck;

public class CsCheckTests
{
    [Fact]
    public void Sort_AlwaysSorted()
    {
        Gen.Int.Array[0, 100].Sample(arr =>
        {
            var sorted = arr.OrderBy(x => x).ToArray();
            for (int i = 1; i < sorted.Length; i++)
                Assert.True(sorted[i - 1] <= sorted[i]);
        });
    }
}
```

---

## 15. Snapshot 測試

### 15.1 Verify

```csharp
// 安裝: dotnet add package Verify.Xunit
using VerifyXunit;

[UsesVerify]
public class SnapshotTests
{
    [Fact]
    public Task SerializationSnapshot()
    {
        var person = new Person
        {
            Name = "Alice",
            Age = 30,
            Address = new Address { City = "Taipei" }
        };

        return Verify(person);
        // 第一次運行: 建立 .verified.txt
        // 後續運行: 比對結果，不同則失敗
    }

    [Fact]
    public Task ApiResponseSnapshot()
    {
        var response = new
        {
            Status = 200,
            Data = new[] { "item1", "item2" }
        };

        return Verify(response);
    }
}
```

### 15.2 Inline Snapshot

```csharp
// 安裝: dotnet add package Meziantou.Framework.InlineSnapshotTesting
using Meziantou.Framework.InlineSnapshotTesting;

[Fact]
public void InlineSnapshotTest()
{
    var result = GenerateOutput();

    // Snapshot 直接存在程式碼內
    InlineSnapshot.Validate(result, """
        Expected output here
        """);
}
```

---

## 16. 架構測試 (Architecture Testing)

### 16.1 ArchUnitNET

```csharp
// 安裝: dotnet add package TngTech.ArchUnitNET.xUnit
using ArchUnitNET.Domain;
using ArchUnitNET.Loader;
using ArchUnitNET.Fluent;
using static ArchUnitNET.Fluent.ArchRuleDefinition;

public class ArchitectureTests
{
    private static readonly Architecture Arch =
        new ArchLoader()
            .LoadAssemblies(typeof(MyApp.Core.Startup).Assembly)
            .Build();

    [Fact]
    public void Services_ShouldNotDependOnControllers()
    {
        Types().That().ResideInNamespace("MyApp.Core.Services")
            .Should().NotDependOnAny(
                Types().That().ResideInNamespace("MyApp.Api.Controllers"))
            .Check(Arch);
    }

    [Fact]
    public void Interfaces_ShouldStartWithI()
    {
        Interfaces().Should().HaveNameStartingWith("I")
            .Check(Arch);
    }
}
```

### 16.2 NetArchTest

```csharp
// 安裝: dotnet add package NetArchTest.Rules
using NetArchTest.Rules;

[Fact]
public void Domain_ShouldNotReferenceInfrastructure()
{
    var result = Types.InAssembly(typeof(DomainEntity).Assembly)
        .ShouldNot()
        .HaveDependencyOn("MyApp.Infrastructure")
        .GetResult();

    Assert.True(result.IsSuccessful);
}
```

---

## 17. Web UI 測試自動化

### 17.1 Playwright for .NET

```csharp
// 安裝: dotnet add package Microsoft.Playwright
//        dotnet add package Microsoft.Playwright.MSTest
using Microsoft.Playwright;
using Microsoft.Playwright.MSTest;

[TestClass]
public class WebTests : PageTest
{
    [TestMethod]
    public async Task HomePage_HasTitle()
    {
        await Page.GotoAsync("https://example.com");
        await Expect(Page).ToHaveTitleAsync(new Regex("Example"));
    }

    [TestMethod]
    public async Task Login_WithValidCredentials()
    {
        await Page.GotoAsync("https://myapp.com/login");
        await Page.FillAsync("#username", "user@test.com");
        await Page.FillAsync("#password", "TestPass123!");
        await Page.ClickAsync("button[type=submit]");
        await Expect(Page.Locator(".dashboard")).ToBeVisibleAsync();
    }
}
```

### 17.2 Selenium (Atata Framework)

```csharp
// 安裝: dotnet add package Atata
using Atata;

[TestFixture]
public class AtataTests
{
    [SetUp]
    public void SetUp() =>
        AtataContext.Configure()
            .UseChrome()
            .UseBaseUrl("https://myapp.com")
            .Build();

    [TearDown]
    public void TearDown() =>
        AtataContext.Current?.Dispose();

    [Test]
    public void SearchTest()
    {
        Go.To<HomePage>()
            .Search.Set("test query")
            .SearchButton.Click();
    }
}
```

---

## 18. 安全性測試 (Security Testing)

| 工具 | 類型 | 授權 |
|------|------|------|
| SonarQube Community | SAST | 免費開源 |
| HCL AppScan CodeSweep | SAST (VS Code) | 免費 |
| PVS-Studio | SAST | OSS 免費 |
| Snyk | SAST + SCA | 個人免費 |
| `dotnet list package --vulnerable` | SCA | 內建 |

```bash
# 檢查 NuGet 套件漏洞
dotnet list package --vulnerable
dotnet list package --deprecated

# SonarQube Scanner
dotnet tool install -g dotnet-sonarscanner
dotnet sonarscanner begin /k:"myproject" /d:sonar.host.url="http://localhost:9000"
dotnet build
dotnet sonarscanner end
```

---

## 19. 日誌驗證 (Log Verification)

```csharp
// ILogger 測試 (Meziantou)
// 安裝: dotnet add package Meziantou.Extensions.Logging.InMemory
using Meziantou.Extensions.Logging.InMemory;

[Fact]
public void Service_LogsWarning()
{
    var loggerProvider = new InMemoryLoggerProvider();
    var logger = loggerProvider.CreateLogger<MyService>();
    var service = new MyService(logger);

    service.ProcessRiskyOperation();

    Assert.Contains(loggerProvider.Logs,
        log => log.Level == LogLevel.Warning
            && log.Message.Contains("risky"));
}

// Serilog 測試
// 安裝: dotnet add package Serilog.Sinks.InMemory
using Serilog.Sinks.InMemory;

[Fact]
public void Serilog_CapturesEvents()
{
    var logger = new LoggerConfiguration()
        .WriteTo.InMemory()
        .CreateLogger();

    logger.Warning("Something happened: {Detail}", "test");

    InMemorySink.Instance.LogEvents
        .Should().ContainSingle()
        .Which.MessageTemplate.Text
        .Should().Contain("Something happened");
}
```

---

## 20. 效能測試

### 20.1 BenchmarkDotNet

```csharp
// 安裝: dotnet add package BenchmarkDotNet
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser]
[Orderer(BenchmarkDotNet.Order.SummaryOrderPolicy.FastestToSlowest)]
public class StringBenchmarks
{
    [Benchmark(Baseline = true)]
    public string Concat() => "Hello" + " " + "World";

    [Benchmark]
    public string Interpolation() => $"Hello World";

    [Benchmark]
    public string StringBuilder()
    {
        var sb = new System.Text.StringBuilder();
        sb.Append("Hello");
        sb.Append(' ');
        sb.Append("World");
        return sb.ToString();
    }
}

// 執行
// BenchmarkRunner.Run<StringBenchmarks>();
```

---

## 21. .NET 建置指南 (Build Guide)

### 21.1 基本建置命令

```bash
# 還原套件
dotnet restore

# 建置
dotnet build
dotnet build --configuration Release
dotnet build --no-restore

# 發佈
dotnet publish -c Release -o ./publish

# 清理
dotnet clean

# 打包 NuGet
dotnet pack -c Release
```

### 21.2 Directory.Build.props (共用建置設定)

```xml
<!-- 放在 solution 根目錄的 Directory.Build.props -->
<Project>
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest-recommended</AnalysisLevel>
  </PropertyGroup>
</Project>
```

### 21.3 CI/CD 建置與測試

```yaml
# GitHub Actions 範例
name: .NET CI

on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '9.0.x'

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --no-restore --configuration Release

      - name: Test
        run: dotnet test --no-build --configuration Release \
          --collect:"XPlat Code Coverage" \
          --logger "trx;LogFileName=results.trx" \
          --results-directory ./TestResults

      - name: Upload Coverage
        uses: codecov/codecov-action@v4
        with:
          directory: ./TestResults

      - name: Upload Test Results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: ./TestResults
```

```yaml
# Azure DevOps Pipeline 範例
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: UseDotNet@2
    inputs:
      version: '9.0.x'

  - script: dotnet restore
    displayName: 'Restore'

  - script: dotnet build --configuration Release --no-restore
    displayName: 'Build'

  - task: DotNetCoreCLI@2
    displayName: 'Test'
    inputs:
      command: 'test'
      arguments: '--configuration Release --collect:"XPlat Code Coverage"'

  - task: PublishCodeCoverageResults@2
    inputs:
      summaryFileLocation: '**/coverage.cobertura.xml'
```

---

## 22. 最佳實踐 (Best Practices)

### 22.1 命名慣例

```
方法名稱_測試情境_預期結果  (Microsoft 推薦)

✅ Add_SingleNumber_ReturnsSameNumber
✅ GetUser_InvalidId_ThrowsNotFoundException
✅ PlaceOrder_EmptyCart_ReturnsFalse

❌ Test1
❌ TestAdd
❌ ItWorks
```

### 22.2 AAA 模式 (Arrange-Act-Assert)

```csharp
[Fact]
public void Discount_PremiumUser_Gets20Percent()
{
    // Arrange — 準備測試資料和環境
    var user = new User { IsPremium = true };
    var service = new DiscountService();

    // Act — 執行被測試的操作
    var discount = service.CalculateDiscount(user);

    // Assert — 驗證結果
    Assert.Equal(0.20m, discount);
}
```

### 22.3 測試金字塔

```
        /  E2E  \           少量但覆蓋關鍵流程
       /----------\
      / Integration \       適量驗證元件互動
     /----------------\
    /    Unit Tests     \   大量、快速、獨立
   /____________________\
```

### 22.4 核心原則

| 原則 | 說明 |
|------|------|
| **F.I.R.S.T.** | Fast, Isolated, Repeatable, Self-Validating, Timely |
| **不測基礎設施** | 單元測試不碰 DB、檔案、網路 |
| **測公開方法** | 透過公開 API 間接測試私有方法 |
| **避免測試邏輯** | 測試內不寫 `if`/`for`/`while`，用 `[Theory]` 替代 |
| **一個測試一個 Act** | 每個測試只驗證一件事 |
| **避免 Magic String** | 硬編碼值用常數取代 |
| **Helper > Setup** | 偏好 helper method 而非 `[SetUp]` / `[TestInitialize]` |
| **使用 Seam 模式** | 對靜態依賴（如 `DateTime.Now`）注入介面 |
| **80% 覆蓋率目標** | 追求品質而非數字，不要盲目追高 |

### 22.5 InternalsVisibleTo

```csharp
// AssemblyInfo.cs 或 .csproj
// 讓測試專案可以存取 internal 成員

// 方法 1: 在 .csproj
<ItemGroup>
  <InternalsVisibleTo Include="MyApp.Tests" />
</ItemGroup>

// 方法 2: 在 AssemblyInfo.cs
[assembly: InternalsVisibleTo("MyApp.Tests")]
```

---

## 23. 常見問題排解 (Troubleshooting)

### 23.1 測試探索失敗

```bash
# 確認測試框架參考正確
dotnet list package

# 重建專案
dotnet clean && dotnet build

# 詳細日誌
dotnet test --verbosity detailed

# 檢查 .NET SDK 版本
dotnet --info
```

### 23.2 平行測試衝突

```csharp
// MSTest: 停用平行
[assembly: DoNotParallelize]

// xUnit: 使用集合隔離共享資源
[Collection("Database")]
public class DbTest1 { }

[Collection("Database")]
public class DbTest2 { }
```

### 23.3 非同步測試注意事項

```csharp
// ✅ 正確: 回傳 Task
[Fact]
public async Task AsyncTest_Correct()
{
    var result = await service.GetAsync();
    Assert.NotNull(result);
}

// ❌ 錯誤: async void (MSTEST0040 偵測)
[Fact]
public async void AsyncTest_Wrong()
{
    // 例外可能被吞掉或導致測試主機崩潰
    var result = await service.GetAsync();
    Assert.NotNull(result);
}
```

---

## 24. 完整專案結構範例

```
MyApp/
├── src/
│   ├── MyApp.Core/              # 核心業務邏輯
│   │   ├── Services/
│   │   ├── Models/
│   │   └── Interfaces/
│   ├── MyApp.Infrastructure/    # 基礎設施 (DB, 外部 API)
│   └── MyApp.Api/               # Web API
├── tests/
│   ├── MyApp.Core.UnitTests/    # 單元測試
│   │   ├── Services/
│   │   └── MyApp.Core.UnitTests.csproj
│   ├── MyApp.IntegrationTests/  # 整合測試
│   │   └── MyApp.IntegrationTests.csproj
│   └── MyApp.E2ETests/          # 端到端測試
│       └── MyApp.E2ETests.csproj
├── Directory.Build.props
├── global.json
├── .editorconfig
└── MyApp.sln
```

```xml
<!-- tests/MyApp.Core.UnitTests/MyApp.Core.UnitTests.csproj -->
<Project Sdk="MSTest.Sdk/4.1.0">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\src\MyApp.Core\MyApp.Core.csproj" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="FluentAssertions" Version="8.*" />
    <PackageReference Include="Moq" Version="4.*" />
    <PackageReference Include="Bogus" Version="35.*" />
    <PackageReference Include="AutoFixture" Version="4.*" />
    <PackageReference Include="coverlet.collector" Version="6.*" />
  </ItemGroup>
</Project>
```

---

## 25. 工具速查表 (Cheat Sheet)

### CLI 命令

| 命令 | 說明 |
|------|------|
| `dotnet new mstest` | 建立 MSTest 專案 |
| `dotnet new xunit` | 建立 xUnit 專案 |
| `dotnet new nunit` | 建立 NUnit 專案 |
| `dotnet test` | 執行測試 |
| `dotnet test --filter "Name~Unit"` | 篩選測試 |
| `dotnet test --collect:"XPlat Code Coverage"` | 收集覆蓋率 |
| `dotnet test --logger trx` | 輸出 TRX 報告 |
| `dotnet test -t:Test` | MSBuild target 模式 |
| `dotnet stryker` | 變異測試 |
| `dotnet build -c Release` | Release 建置 |
| `dotnet publish -c Release` | 發佈 |
| `dotnet list package --vulnerable` | 檢查漏洞 |

### NuGet 套件速查

| 套件 | 用途 |
|------|------|
| `MSTest` | 測試框架 (metapackage) |
| `xunit` | xUnit 框架 |
| `NUnit` | NUnit 框架 |
| `Moq` | Mock 框架 |
| `NSubstitute` | Mock 框架 (替代) |
| `FakeItEasy` | Mock 框架 (替代) |
| `FluentAssertions` | 流暢斷言 |
| `Shouldly` | 斷言框架 |
| `Bogus` | 假資料生成 |
| `AutoFixture` | 自動測試資料 |
| `Testcontainers` | Docker 容器化測試 |
| `WireMock.Net` | HTTP API Stub |
| `Reqnroll` | BDD (Gherkin) |
| `Verify` | Snapshot 測試 |
| `Stryker.NET` | 變異測試 |
| `FsCheck` | Property-Based 測試 |
| `ArchUnitNET` | 架構測試 |
| `NetArchTest` | 架構規則測試 |
| `coverlet.collector` | 覆蓋率收集 |
| `BenchmarkDotNet` | 效能基準測試 |
| `Microsoft.Playwright` | 瀏覽器 E2E 測試 |
| `Microsoft.AspNetCore.Mvc.Testing` | ASP.NET 整合測試 |

---

## 26. 參考資源

### 官方文件
- [Testing in .NET](https://learn.microsoft.com/en-us/dotnet/core/testing/)
- [Unit testing best practices](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)
- [MSTest documentation](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-mstest-getting-started)
- [MSTest 3.8 Highlights](https://devblogs.microsoft.com/dotnet/mstest-3-8-highlights/)
- [Microsoft.Testing.Platform](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-platform-intro)

### 社區資源
- [awesome-dotnet-testing](https://github.com/ilya-chumakov/awesome-dotnet-testing)
- [awesome-dotnet-tips - Testing](https://github.com/meysamhadeli/awesome-dotnet-tips/blob/main/docs/testing/testing.md)
- [Martin Fowler - Testing](https://martinfowler.com/testing/)
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)

### 推薦文章
- [First-Class Tests (Uncle Bob)](https://blog.cleancoder.com/uncle-bob/2017/05/05/TestDefinitions.html)
- [Clean Testing: Clean Architecture with .NET Core (Jason Taylor)](https://www.youtube.com/watch?v=hV43fiHYBb4)
- [Software Testing Guide (Martin Fowler)](https://martinfowler.com/testing/)
- [Introducing Awesome .NET Testing](https://medium.com/@ilya-chumakov/introducing-awesome-net-testing-c24a2a3f5b28)
