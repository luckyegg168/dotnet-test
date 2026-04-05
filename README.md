# .NET Testing & Build Skill 🧪

> 完整的 .NET 測試與建置技能指南 — 涵蓋 MSTest、xUnit、NUnit、Mocking、BDD、Code Coverage、CI/CD 及所有主流測試工具。

## 📁 專案結構

```
dotnet-test/
├── SKILL.md              # 主要技能文檔 (完整指南)
├── KNOWLEDGE-GRAPH.md    # 知識圖譜 (Mermaid 圖形)
└── README.md             # 本檔案
```

## 🎯 涵蓋範圍

| 類別 | 內容 |
|------|------|
| **測試框架** | MSTest 3.8+, xUnit.net v3, NUnit 4, TUnit, Fixie |
| **測試平台** | VSTest, Microsoft.Testing.Platform (MTP) |
| **斷言庫** | Fluent Assertions, Shouldly, NFluent |
| **Mock 框架** | Moq, NSubstitute, FakeItEasy, mockhttp, WireMock.Net |
| **BDD** | Reqnroll (SpecFlow 繼承), LightBDD, BDTest |
| **測試資料** | Bogus, AutoFixture, AutoBogus |
| **整合測試** | WebApplicationFactory, Testcontainers |
| **E2E 測試** | Playwright (.NET), Atata (Selenium) |
| **程式碼覆蓋率** | Coverlet, dotnet-coverage, ReportGenerator |
| **變異測試** | Stryker.NET |
| **Snapshot 測試** | Verify, Meziantou inline snapshots |
| **架構測試** | ArchUnitNET, NetArchTest |
| **安全測試** | SonarQube, Snyk, dotnet list --vulnerable |
| **效能測試** | BenchmarkDotNet |
| **建置** | dotnet CLI, Directory.Build.props, CI/CD (GitHub Actions, Azure DevOps) |

## 🚀 快速開始

```bash
# 建立 MSTest 專案 (推薦)
dotnet new mstest -n MyApp.Tests

# 執行測試
dotnet test

# 收集覆蓋率
dotnet test --collect:"XPlat Code Coverage"

# 變異測試
dotnet tool install -g dotnet-stryker && dotnet stryker
```

## 📚 參考來源

- [awesome-dotnet-testing](https://github.com/ilya-chumakov/awesome-dotnet-testing) — Curated .NET 測試工具清單
- [awesome-dotnet-tips](https://github.com/meysamhadeli/awesome-dotnet-tips) — .NET 最佳實踐
- [MSTest 3.8 Highlights](https://devblogs.microsoft.com/dotnet/mstest-3-8-highlights/) — 官方部落格
- [Microsoft Learn - Testing](https://learn.microsoft.com/en-us/dotnet/core/testing/) — 官方文件

## 📝 授權

此技能文檔為開放知識整理，引用內容版權歸原作者所有。
