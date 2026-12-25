# Deploy on macOS

Use this guide to deploy and configure precompiled Virto Commerce Platform V3.

## Prerequisites

* [.NET 10 SDK on Mac OS.](https://docs.microsoft.com/en-us/dotnet/core/install/macos)

    1. [Download .NET Core SDK](https://dotnet.microsoft.com/download/dotnet-core).
    1. Install the LTS version, it will include components for build and launch runtime application.

* [Microsoft SQL Server.](https://www.microsoft.com/en-us/sql-server)

## Install LibSass

To install LibSass:

1. Download the NuGet package [LibSass Host Native for for OS X (x64)](https://www.nuget.org/packages/LibSassHost.Native.osx-x64).
1. Unzip the package.

    ```console
    unzip libsasshost.native.osx-x64.1.x.x.nupkg -d libsass
    ```

1. Move the library to dotnet location path. You can find the location of dotnet using CLI **dotnet --info**  

    ```console
    sudo cp libsass/runtimes/osx-x64/native/libsass.dylib /usr/local/share/dotnet/shared/Microsoft.NETCore.App/10.x.x/
    ```

LibSass is now installed.

## Download precompiled binaries

1. Open the [Releases section of the Virto Commerce Platform](https://github.com/VirtoCommerce/vc-platform/releases) in GitHub.

1. Find **VirtoCommerce.Platform.3.x.x.zip** file. This file contains the prebuilt site and can be executed without additional compilation. The source code is not included. 

1. Download the binaries using the following command:

    ```console
    wget "https://github.com/VirtoCommerce/vc-platform/releases/download/3.x.x/VirtoCommerce.Platform.3.x.x.zip"
    ```

1. Unpack the downloaded file to the local directory **/vc-platform-3** using the following command: 

    ```console
    unzip VirtoCommerce.Platform.3.x.x.zip -d vc-platform-3
    ```

1. Add the back office and the background job engine. The archive contains the Platform only. Platform 3.1092.0 and higher has no built-in back office, and the **Modules** screen cannot install modules without a background job engine:

    1. Download the latest **VirtoCommerce.AdminAngularJs_3.x.x.zip** file that supports your Platform version from the [releases of the Admin AngularJS module](https://github.com/VirtoCommerce/vc-module-admin-angular-js/releases).
    1. Unpack it to the **modules/VirtoCommerce.AdminAngularJs** folder inside the Platform folder.
    1. Download the latest **VirtoCommerce.BackgroundJobs_3.x.x.zip** file that supports your Platform version from the [releases of the Background Jobs module](https://github.com/VirtoCommerce/vc-module-background-jobs/releases).
    1. Unpack it to the **modules/VirtoCommerce.BackgroundJobs** folder inside the Platform folder.

    After the first sign-in, install the other modules from the **Modules** screen. To install the Platform and all default modules with one command, [use Virto Commerce CLI](#use-virto-commerce-cli) instead.

    ![Readmore](media/readmore.png){: width="25"} [Choosing the admin UI](../choosing-admin-ui.md)

Now you have the directory with the precompiled files of the Virto Commerce Platform.

## Use Virto Commerce CLI

To use Virto Commerce CLI (vc-build):

1. Install vc-build using the command:

    ```console
    dotnet tool install -g VirtoCommerce.GlobalTool
    ```

    !!! note
        Global dotnet tools are installed to `~/.dotnet/tools` on macOS. If this directory is not in your **PATH**, add it by appending the following line to your shell profile (**~/.zshrc** or **~/.bash_profile**) and reloading the shell:

        ```console
        export PATH="$PATH:$HOME/.dotnet/tools"
        ```

1. Install the Platform and the modules using the command:

    ```console
    vc-build install
    ```

1. Specify the Platform version (if required) using the command:

    ```console
    vc-build install -version 3.x.x.x
    ```

![Readmore](media/readmore.png){: width="25"} [VC-Build for Packages Management](https://github.com/VirtoCommerce/vc-build/blob/main/docs/CLI-tools/package-management.md)

The Platform and its modules are now installed using Virto Commerce CLI.

## Set up Platform

To set up the Platform:

1. [Configure application strings.](#configure-application-strings)
1. [Run the Platform by CLI "dotnet".](#run-platform-by-cli-dotnet)
1. [Perform initial sign-in.](#perform-initial-sign-in)

### Configure application strings

To configure application strings:

1. Open the **appsettings.json** file in a text editor.
1. In the **ConnectionStrings** section, modify the **VirtoCommerce** node as follows:

    ```json
        "ConnectionStrings": {
            "VirtoCommerce" : "Data Source={SQL Server URL};Initial Catalog={Database name};Persist Security Info=True;User ID={User name};Password={User password};MultipleActiveResultSets=True;Connect Timeout=30"
        },

    ```

    !!! note
        Make sure the user has permission to create new databases.


1.  To display images, specify the public url for assets by updating `Assets:FileSystem:PublicUrl` in the **Assets** section:

    ```json
    "Assets": {
            "Provider": "FileSystem",
            "FileSystem": {
                "RootPath": "~/assets",
                "PublicUrl": "https://localhost:5001/assets/" // Set your Platform application url with port localhost:5001
            },
        },
    ```

1. To configure CMS content storage, specify the public url for content for content by updating `Content:FileSystem:PublicUrl` in the Content section: 

    ```json
    "Content": {
            "Provider": "FileSystem",
            "FileSystem": {
                "RootPath": "~/cms-content",
                "PublicUrl": "https://localhost:5001/cms-content/" // Set your Platform application url with port localhost:5001
            },
        },
    ```

1. Save the **appsettings.json** file to apply the configurations.

The application strings are now configured.

### Run Platform

To run the Platform by CLI:

1. Install and trust HTTPS certificate. Run steps described in [this article](https://learn.microsoft.com/en-us/aspnet/core/security/enforcing-ssl?view=aspnetcore-3.0&tabs=visual-studio%2Clinux-ubuntu#trust-the-aspnet-core-https-development-certificate-on-windows-and-macos-1) to trust the .NET Core SDK HTTPS development certificate on Linux.

    Read more about [enforcing HTTPS in ASP.NET Core.](https://docs.microsoft.com/en-us/aspnet/core/security/enforcing-ssl?view=aspnetcore-3.0&tabs=visual-studio#trust)

1. Ensure the Connection String includes **;TrustServerCertificate=True;** as shown below:

    ```json title="appsettings.json"
    "ConnectionStrings": {
        "VirtoCommerce": "Data Source=(local);Initial Catalog=VirtoCommerce3.net8;Persist Security Info=True;User ID=virto;Password=virto;Connect Timeout=30;TrustServerCertificate=True;"
    },
    ```

1. Run the Platform using the following command:

    ```console
    export ASPNETCORE_URLS="http://+:5000;https://+:5001"
    cd vc-platform-3
    dotnet VirtoCommerce.Platform.Web.dll
    ```

    !!! note
        If ports 5000 or 5001 are occupied on your Mac, you can change the port numbers, for example, use 5002 or any other unoccupied port instead of 5000. 

1. The output in the console will be similar to the following:

    ```console
    Now listening on: http://[::]:5000
    Now listening on: https://[::]:5001
    ```

The Platform is now up and running.

![Readmore](media/readmore.png){: width="25"} [Production and Development modes: defaults that depend on ASPNETCORE_ENVIRONMENT](../production-and-development-modes.md)

### Perform initial sign-in

To access the Platform and perform initial sign-in:

1. Open your browser and type `https://localhost:5001`.
1. If you encounter the **Your connection is not private** error, click **Advanced --> Proceed to...**. This option allows you to proceed to the website even though the browser has detected an issue with the SSL certificate.
   
    !!! note
        For additional details on addressing this error and using a self-signed certificate, refer to [Trust the ASP.NET Core HTTPS development certificate](https://learn.microsoft.com/en-us/aspnet/core/security/enforcing-ssl?view=aspnetcore-8.0&tabs=visual-studio%2Clinux-ubuntu#trust-the-aspnet-core-https-development-certificate-on-windows-and-macos).

1. Upon the first request, the application will create and initialize the database.
1. Once completed, you will be redirected to the sign-in page. Use the following credentials to sign in:

    * Login: admin
    * Password: store

    !!! note
        If you see the **No admin UI is installed on this instance** message instead of the sign-in page, [install an admin UI module](../choosing-admin-ui.md#restore-a-missing-back-office).

Your Platform is ready to go.


<br>
<br>
********

<div style="display: flex; justify-content: space-between;">
    <a href="../linux">← Installation on Linux</a>
    <a href="../start-local">Local install with start-local →</a>
</div>