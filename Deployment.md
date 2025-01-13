### Demo

A demo of the application is available at [moodleassistant.azurewebsites.net](https://moodleassistant.azurewebsites.net/).
If you want to deploy the application on Azure, you can follow the [official guide](https://docs.microsoft.com/en-us/azure/app-service/app-service-web-get-started-dotnet).

### Deploy

First, clone the repository:
```bash
# Clone the repository
git clone https://github.com/S0Ale/MoodleAssistant.git
```

#### Publish

To publish the application, you can run the following commands:
```bash
# Ensure you are in the project's root directory
dotnet publish MoodleAssistant -c Release
```

The app is published in the `MoodleAssistant/bin/Release/net8.0/publish` folder.
You can then deploy the content of this folder on the host.

More informations are available at the [official documentation](https://learn.microsoft.com/en-us/aspnet/core/blazor/host-and-deploy/?view=aspnetcore-9.0).

#### Docker

Before you begin, you need to have Docker installed.
If you do not know Docker please see the [official guide](https://docs.docker.com/get-started/).

To create a Docker container for the application, follow these steps:

```bash
# Ensure you are in the project's root directory
cd MoodleAssistant
docker compose up --build
```

This will build and run the Docker container.
You can access the app at http://localhost:5000. 