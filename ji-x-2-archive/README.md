# ji-x-2 archive parts

The original `ji-x-2.rar` is split into four bytewise parts. Download all four `ji-x-2.rar.part*` files, then concatenate them in order to restore the archive.

```powershell
$parts = @(
  '.\ji-x-2.rar.part01',
  '.\ji-x-2.rar.part02',
  '.\ji-x-2.rar.part03',
  '.\ji-x-2.rar.part04'
)
$out = [System.IO.File]::Create('.\ji-x-2.rar')
try {
  foreach ($part in $parts) {
    $input = [System.IO.File]::OpenRead($part)
    try { $input.CopyTo($out) } finally { $input.Dispose() }
  }
} finally { $out.Dispose() }
Get-FileHash '.\ji-x-2.rar' -Algorithm SHA256
```

Expected SHA-256: `0a19a3979efcac5a66b1611e309d409c841a44db4e8dd1956e545c6d7035d5f7`  
Expected size: `6799954869` bytes.

Per-part sizes and SHA-256 values are in `manifest.json`.
