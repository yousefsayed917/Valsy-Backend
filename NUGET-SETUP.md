# NuGet Setup & Central Package Management (`Valsy-Backend`)

`Valsy-Backend` uses **Central Package Management (CPM)**, shared MSBuild properties, and an isolated `nuget.config` with **Package Source Mapping**:

| File | Purpose |
| :--- | :--- |
| `Directory.Build.props` | Shared MSBuild defaults (`TargetFramework`, `ImplicitUsings`, `Nullable`) across all projects. |
| `Directory.Packages.props` | Single source of truth for every NuGet package version (`ManagePackageVersionsCentrally`). |
| `nuget.config` | Isolates package feeds via `<clear />` and maps all current packages to `nuget.org`. |
| `NUGET-SETUP.md` | Developer guide for clean restores, adding packages, and private feed credentials. |

---

## Step 1: Verify a Clean Restore

Currently, all `Valsy-Backend` packages come from public `nuget.org` — no tokens or extra feeds are required.

To verify a clean restore without relying on your local NuGet cache, restore into a temporary folder:

**Windows (PowerShell):**

```powershell
dotnet restore Valsy-Backend.slnx --packages "$env:TEMP\valsy-nuget-check" -v n
Remove-Item -Recurse -Force "$env:TEMP\valsy-nuget-check"
```

**macOS / Linux:**

```bash
dotnet restore Valsy-Backend.slnx --packages /tmp/valsy-nuget-check -v n && rm -rf /tmp/valsy-nuget-check
```

---

## Step 2: Adding or Updating Packages Under CPM

1. **Add or update the version once** in `Directory.Packages.props`:
   ```xml
   <PackageVersion Include="Your.Package.Name" Version="1.2.3" />
   ```
2. **Reference the package without `Version`** in the target `.csproj`:
   ```xml
   <PackageReference Include="Your.Package.Name" />
   ```
   *(Putting a `Version` attribute inside a `.csproj` when CPM is active triggers `NU1008`.)*

---

## Step 3: Adding Private Feeds Later (Optional — GitHub Packages)

> ⚠️ Never put tokens or passwords in the repository's `nuget.config` and never commit secrets. Credentials go only in your **user-level** NuGet config or environment variables.

If you later publish internal `Valsy.*` NuGet packages to a private feed (such as GitHub Packages):

1. Add the feed and a scoped `<packageSource>` mapping (`Valsy.*`) in `nuget.config` (while keeping `nuget.org` scoped cleanly so dependency-confusion attacks are blocked).
2. Generate a GitHub Personal Access Token (classic) with `read:packages` scope.
3. Store your credentials **outside** the repo:

**Option A — CLI (Windows PowerShell, encrypted):**

```powershell
dotnet nuget add source "https://nuget.pkg.github.com/<ORG_OR_USER>/index.json" `
  --name "<FEED_KEY>" `
  --username "<GITHUB_USERNAME>" `
  --password "<GITHUB_PAT>" `
  --configfile "$env:APPDATA\NuGet\NuGet.Config"
```

**Option B — CLI (macOS / Linux):**

```bash
dotnet nuget add source "https://nuget.pkg.github.com/<ORG_OR_USER>/index.json" \
  --name "<FEED_KEY>" \
  --username "<GITHUB_USERNAME>" \
  --password "<GITHUB_PAT>" \
  --store-password-in-clear-text \
  --configfile ~/.nuget/NuGet/NuGet.Config
```

**Option C — Environment Variable (CI & Containers):**

```powershell
[Environment]::SetEnvironmentVariable("NuGetPackageSourceCredentials_<FEED_KEY>", "Username=<GITHUB_USERNAME>;Password=<GITHUB_PAT>", "User")
```

In GitHub Actions, pass `NUGET_AUTH_TOKEN` to `actions/setup-dotnet` matching the feed URL.
