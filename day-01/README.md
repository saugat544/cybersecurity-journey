# Day 1: File integrity, access control and subnetting

- **Goal:** understand how security teams check whether a file has been changed, and test it myself.
- **Maps to:** CompTIA Security+ SY0-701, objective 1.2
- **Tools:** Windows PowerShell, VirusTotal

## Summary

| Test | Result |
|---|---|
| Change one letter inside a file | The hash changes completely |
| Copy a file under a new name | The hash stays the same |
| Look up a known test file by hash | 66 of 68 security tools detected it |

## Lab 1: Does changing one letter change the hash?

```powershell
'saugat' | Out-File $HOME\me.txt
Get-FileHash $HOME\me.txt

'Saugat' | Out-File $HOME\me.txt
Get-FileHash $HOME\me.txt
```

| File content | SHA-256 (first 12 characters) |
|---|---|
| `saugat` | `C22B2E8D28FD` |
| `Saugat` | `AD873A6FE9CC` |

![Two different hashes after changing one letter](day01-hashing.png)

One capital letter gave a completely different hash. This is the **avalanche effect**.

## Lab 2: Does renaming a file change the hash?

I expected a new name to give a new hash. I was wrong, so I tested it.

```powershell
Copy-Item $HOME\me.txt $HOME\cat.txt
Get-FileHash $HOME\me.txt
Get-FileHash $HOME\cat.txt
```

![The same hash for both file names](day01-rename-test.png)

Both files gave `3E653EF3E4F3...`. A hash is calculated from the content, not the file name.

**Why it matters:** renaming `virus.exe` to `holiday.jpg` does not hide it from a hash check.

## Lab 3: Checking a file by its hash

I searched VirusTotal for the hash of **EICAR**, a harmless file made for testing antivirus. 66 of 68 tools detected it. I only searched the hash, so I never had to download or open the file.

A result of 0 would not prove a file is safe. It could be new malware that nobody has reported yet.

## Errors I fixed

| Error | Cause | Fix |
|---|---|---|
| `argument "path" is null` | I did not say where to save the file | Added `$HOME\me.txt` |
| `Get-ChildenItem is not recognized` | Spelling mistake | `Get-ChildItem` |
| `Cannot find path ... does not exist` | I hashed a file before creating it | Made the copy first |

## Other topics covered

- **AAA:** authentication (who are you), authorization (what can you do), accounting (what did you do)
- **Digital signatures:** the private key signs, the public key verifies
- **Subnetting:** 20 practice problems on network size, network address, usable range and broadcast

## Key takeaway

A hash shows that a file changed. It does not show who changed it, and it does not prove a file is safe. A valid digital signature adds proof of who signed it.
