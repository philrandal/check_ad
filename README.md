# check_ad

A Nagios plugin, written in PowerShell, that checks the health of an Active Directory domain controller by running `dcdiag` and parsing its output.

It is based on the old `check_ad.vbs` plugin from [Nagios Exchange](https://exchange.nagios.org/directory/Plugins/Operating-Systems/Windows/Active-Directory-(AD)-Check/details).

## What it checks

`dcdiag.exe` is run once with these tests:

| Test | Notes |
|------|-------|
| `connectivity` | |
| `services` | |
| `replications` | |
| `advertising` | |
| `fsmocheck` | |
| `ridmanager` | Skipped on read-only domain controllers (RODCs) |
| `machineaccount` | |
| `kccevent` | |
| `sysvolcheck` | |
| `dns /dnsbasic` | Basic DNS tests |

Every test starts as CRITICAL and is only marked OK when `dcdiag` reports `passed test <name>`. A test that fails, or that never reports a result, stays CRITICAL. For tests that run once per partition (such as `dns` and `fsmocheck`), a single failure keeps the test CRITICAL even if other partitions pass.

## Requirements

- A Windows domain controller
- PowerShell with the `ActiveDirectory` module (part of RSAT / the AD DS role)
- `dcdiag.exe` at `c:\windows\system32\dcdiag.exe`
- A user account with enough rights to run `dcdiag` (for example, the account your Nagios agent runs as)
- English-language `dcdiag` output (the script looks for the strings `passed test` and `failed test`)

## Output and exit codes

The plugin prints a single line and exits with the usual Nagios codes:

| Exit code | State | When |
|-----------|-------|------|
| 0 | OK | Every test passed |
| 2 | CRITICAL | At least one test failed or did not report |
| 3 | UNKNOWN | The `ActiveDirectory` module could not be loaded |

Example output:

```
OK - connectivity: OK. services: OK. replications: OK. advertising: OK. fsmocheck: OK. ridmanager: OK. machineaccount: OK. kccevent: OK. sysvolcheck: OK. dns /dnsbasic: OK.
```

## Usage

Copy `check_ad.ps1` to the domain controller and run it from your monitoring agent. For example, with NSClient++ you might define a scripted check like this (adjust the path and options to suit your setup):

```
[/settings/external scripts/scripts]
check_ad = cmd /c echo scripts\check_ad.ps1; exit($lastexitcode) | powershell.exe -command -
```

To test by hand, run it from an elevated PowerShell prompt on the DC:

```powershell
.\check_ad.ps1
echo $LASTEXITCODE
```

## Debugging

Set `$debug = $true` near the top of `check_ad.ps1` to print the raw `dcdiag` output and how each line is parsed.

## Licence

GNU General Public License v2. See [LICENSE](LICENSE).
