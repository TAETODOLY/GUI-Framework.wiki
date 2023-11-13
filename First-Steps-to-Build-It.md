# Steps to Build a C# - NUnit - Selenium Framework from Scratch

Follow these steps to set up a robust C# NUnit Selenium framework, ensuring each component is correctly implemented for efficient and scalable test automation.

## Step 1: Set Up the Solution Structure

### 1.1 Create a New Project: WebDriverProvider
This is a Class Library project that will house the core components of the Selenium framework.

#### Components to Include:
- **Classes:** Core classes for Selenium interactions. This is where the WebDriver is going to be stored.
- **Enums:** Enumeration types for better code readability and maintenance.
- **Interfaces:** Define contracts for WebDriver implementations.
- **Configurations:** Manage settings for WebDriver instances.
- **Extensions:** Extend Selenium functionalities.

### 1.2 Create a New Project: ConfigurationProvider
Another Class Library project focused on configuration management.

#### Components to Include:
- **Classes:** Manage application configurations and settings.
- **Docker:** Store yml files where Selenium Grid and the remote browser drivers are going to be stored.

## Step 2: Create the Test Project

### 2.1 New Project: TestSolution
Set up an NUnit test project for writing and executing tests.

#### Components to Include:
- **Features:** SpecFlow feature files describing the tests in Gherkin syntax.
- **StepDefinitions:** Bind steps in feature files to C# methods.
- **Hooks:** Setup and teardown actions for tests.
- **PageObjects:** Encapsulate page-specific actions and elements.
- **Models:** Data models used in tests.
- **Configurations:** Test-specific settings and configurations.
- **TestData:** Manage test data for various scenarios.

## Step 3: Install Necessary NuGet Packages

Ensure the following NuGet packages are installed to leverage their functionalities:

- `Selenium.WebDriver` - [Selenium.WebDriver 4.15.0](https://www.nuget.org/packages/Selenium.WebDriver).
- `WebDriverManager` - [WebDriverManager 2.17.1](https://www.nuget.org/packages/WebDriverManager).
- `Microsoft.Extensions.Configuration` - [Microsoft.Extensions.Configuration 7.0.0](https://www.nuget.org/packages/Microsoft.Extensions.Configuration).
- `Microsoft.Extensions.Configuration.Json` - [Microsoft.Extensions.Configuration.Json 7.0.0](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Json).
- `Microsoft.Extensions.Configuration.Binder` - [Microsoft.Extensions.Configuration.Binder 7.0.4](https://www.nuget.org/packages/Microsoft.Extensions.Configuration.Binder).
- `DotNetSeleniumExtras.WaitHelpers` - [DotNetSeleniumExtras.WaitHelpers 3.11.0](https://www.nuget.org/packages/DotNetSeleniumExtras.WaitHelpers).
- `SpecFlow` - [SpecFlow 3.9.74](https://www.nuget.org/packages/SpecFlow).
- `SpecFlow.Tools.MsBuild.Generation` - [SpecFlow.Tools.MsBuild.Generation 4.0.31](https://www.nuget.org/packages/SpecFlow.Tools.MsBuild.Generation/4.0.31-beta).


These packages provide the necessary tools and extensions for WebDriver management, configuration handling, and SpecFlow integration for BDD approach in NUnit.

---

By following these steps, you can build a structured and efficient automation framework using C#, NUnit, and Selenium, along with SpecFlow for BDD.
