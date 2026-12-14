# Testing

The original 2.1.0 implementation passed 49 manual checks on Windows / PowerShell 7.7.1, including read-only hash comparisons. The public edition preserves executable code byte-for-byte; its new synthetic fixtures require a fresh runtime check before publication.

From the extracted repository directory:

```powershell
$fb = '.\samples\SAMPLE-FB80.ebc'
$fba = '.\samples\SAMPLE-FBA133.ebc'
$beforeFB = (Get-FileHash $fb).Hash
$beforeFBA = (Get-FileHash $fba).Hash
.\View-EBCDIC.ps1 -Ver
Get-Help .\View-EBCDIC.ps1 -Full
.\View-EBCDIC.ps1 $fb -Start 210 -Count 1 -Hex -Cols
.\View-EBCDIC.ps1 $fba -RECFM FBA -Bottom 5 -Hex -Cols
.\View-EBCDIC.ps1 $fb -Start 335 -Count 20
.\View-EBCDIC.ps1 $fb -Top
.\View-EBCDIC.ps1 $fba -RECFM FBA -Bottom
.\View-EBCDIC.ps1 $fba -RECFM FBA -Top 70
.\View-EBCDIC.ps1 $fb -Stats -SHA256
.\View-EBCDIC.ps1 $fba -RECFM FBA -Stats -SHA256
```

Expected: version 2.1.0; complete help; record 210 control bytes as documented in samples/README.md; FBA records 63–67; FB 335–339; FB 1–25; FBA 43–67; FBA 1–67. Stats: FB 27120 bytes/339 records, FBA 8911 bytes/67 records, 132 data bytes per FBA record, zero partial bytes. Hashes must match samples/SHA256SUMS.txt. Stats must not dump records.

Negative tests (each must reject without displaying records):

```powershell
.\View-EBCDIC.ps1 $fb -Start 0
.\View-EBCDIC.ps1 $fb -Count 0
.\View-EBCDIC.ps1 $fb -Start 340
.\View-EBCDIC.ps1 $fb -Top 100
.\View-EBCDIC.ps1 $fb -Top -Bottom
.\View-EBCDIC.ps1 $fb -Top 5 -Start 2
.\View-EBCDIC.ps1 $fb -Stats -Hex
.\View-EBCDIC.ps1 $fb -LRECL 81
```

Finally verify that both files remain unchanged and compare hashes against the supplied reference manifest:

```powershell
$beforeFB -eq (Get-FileHash $fb).Hash
$beforeFBA -eq (Get-FileHash $fba).Hash
Get-FileHash $fb,$fba -Algorithm SHA256
Get-Content .\samples\SHA256SUMS.txt
```

Both comparisons must be True. No test should modify input files.
