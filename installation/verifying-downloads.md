# Verify the downloaded packages

This page describes how you can check that the SpecSync package you have downloaded is the one we released and that it has not been changed since. The method depends on where you get SpecSync from.

| Channel | How to verify | Available from |
| --- | --- | --- |
| [nuget.org](#nuget-packages) (.NET tool, .NET Console App) | Signed package (NuGet author signature) and signed binaries | All versions of the supported version lines (v5 and v3.4) |
| [Direct download](#direct-download-packages) for Windows or any platform | SHA-256 checksum, signed package and signed binaries | v5.7.0 and v3.4.36 |
| [Direct download](#native-binaries-for-linux-and-macos) of the native binaries for Linux and macOS | SHA-256 checksum | v5.7.0 and v3.4.36 |
| [Docker image](#docker-image) | Image digest | v5.7.0 and v3.4.36 |

The checksums and the image digests are published on the [Downloads](../downloads.md) page of this documentation site, which is hosted separately from the server the packages are downloaded from. So a changed package on the download server would not match the published checksum.

The checksums of each release are also kept, with their full history, in the `checksums` folder of our public GitHub repository [specsolutions/specsync-security](https://github.com/specsolutions/specsync-security).

## The signing certificate

SpecSync packages and the SpecSync binaries in them are signed with a code signing certificate issued to one of the two Spec Solutions companies: **Spec Solutions Kft.** (Budapest, Hungary) or **Spec Solutions d.o.o.** (Ljubljana, Slovenia). Both are valid signers of SpecSync. The signatures have a timestamp, so they stay valid after the certificate expires.

Only the binaries of SpecSync itself carry our signature. The third-party libraries in the packages are signed by their own vendors, or not signed at all.

## NuGet packages

We recommend installing SpecSync from [nuget.org](https://www.nuget.org/packages/SpecSync.AzureDevOps), as a [.NET tool](dotnet-core-tool.md) or as a [.NET Console App](dotnet-console.md). nuget.org checks the author signature of every package we publish, adds its own repository signature, and does not allow a published package version to be changed.

To check a package yourself, download it from its nuget.org page ("Download package") and run:

```bash
dotnet nuget verify --all SpecSync.AzureDevOps.<version>.nupkg -v normal
```

The command succeeds and lists two signatures: an `Author` signature with the subject `CN=Spec Solutions Kft.` or `CN=Spec Solutions d.o.o.` and a `Repository` signature of `NuGet.org Repository by Microsoft`.

## Direct download packages

The Windows (`SpecSync.AzureDevOps.Console.<version>.zip`) and the "any platform" (`SpecSync.AzureDevOps.<version>.zip`) packages on the [Downloads](../downloads.md) page are the same signed NuGet packages as on nuget.org, with a `.zip` extension. You can verify them in three ways.

### Checksum

The [Downloads](../downloads.md) page lists the SHA-256 checksums of the packages of each release in `SHA256SUMS` format. Save the checksum lines of your release to a file named `SHA256SUMS` in the folder of the downloaded files, and run:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

On Windows, compute the checksum with PowerShell and compare it with the published one:

```powershell
Get-FileHash .\SpecSync.AzureDevOps.Console.<version>.zip -Algorithm SHA256
```

### Package signature

Rename the downloaded `.zip` file to `.nupkg` and verify it the same way as a [NuGet package](#nuget-packages). It shows only the `Author` signature of Spec Solutions, because the repository signature is added by nuget.org. For the same reason, the file is not byte-identical with the package downloaded from nuget.org, but its content is the same.

### Binary signatures (Windows)

After extracting the package, you can check the signature of the SpecSync executable and libraries in PowerShell, for example:

```powershell
Get-AuthenticodeSignature .\tools\SpecSync4AzureDevOps.exe | Format-List Status, SignerCertificate
```

The status is `Valid` and the signer is `CN=Spec Solutions Kft.` or `CN=Spec Solutions d.o.o.`. You can also check it in the "Digital Signatures" tab of the file properties in Windows Explorer.

{% hint style="warning" %}
The direct download packages of earlier versions (before v5.7.0 and v3.4.36) contain unsigned binaries and have no published checksums. If you need to verify the package, please use the same version from nuget.org.
{% endhint %}

## Native binaries for Linux and macOS

The [native binaries](native-binaries.md) for Linux and macOS (`SpecSync.AzureDevOps.<version>-linux-x64.zip`, `SpecSync.AzureDevOps.<version>-osx-x64.zip`) are not signed, because Linux and macOS do not check Windows code signatures. Verify them with the published checksum:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

On macOS, if `sha256sum` is not available, use `shasum -a 256 -c --ignore-missing SHA256SUMS`.

## Docker image

The [official Docker image](docker-image.md) is not signed. The [Downloads](../downloads.md) page lists the digest of the image of each release (`sha256:...`). A digest identifies the content of the image, so if you pull or run the image by its digest instead of a tag, Docker checks that you get exactly that image:

```bash
docker pull specsolutions/specsync@sha256:<digest>
```

You can use the same `specsolutions/specsync@sha256:<digest>` reference in `docker run` and in your pipeline definitions. This also protects you against a tag being moved to a different image.

## Reporting a problem

If a package does not pass these checks, please do not use it, and report it to [specsync@specsolutions.eu](mailto:specsync@specsolutions.eu). See the [Security](../contact/security.md) page for details.
