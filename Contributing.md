## Getting Started

In this guide, you'll set up all you need to begin contributing to the project.

### Step 0: Prerequisites

To compile and run the application, you need to have the following tools installed:
* [.NET Core 8.0 SDK](https://dotnet.microsoft.com/download)
* [Node.js](https://nodejs.org/en/download/)

#### On Linux

If you're using Linux, please follow the [official guide](https://learn.microsoft.com/en-us/dotnet/core/install/linux) to install .NET

### Step 1: Repository

Now you can clone the repository:
```bash
git clone https://github.com/S0Ale/MoodleAssistant.git
```

### Step 2: Compile & Run the app

Then, you can run the following commands:
```bash
# You must be in the root directory of the project
cd MoodleAssistant # Go to the project folder
dotnet build # build the application
dotnet run # Run the application
```

You can also open the project or the solution and run with your preferred IDE/Editor (e.g. Visual Studio).

### Step 4: Test the application

You can test the application by running these commands:
```bash
# You must be in the root directory of the project

# Unit tests
cd MoodleAssistant.UnitTest
dotnet test

# Integration tests (NOTE: you must have an instance of the app already running)
cd MoodleAssistant.IntegrationTest
dotnet test
```

### Step 5: End

Now you're all good to go to begin contributing!
We recommend you to follow these steps:
- Learn more about MoodleAssistant at the [Reference Page]()