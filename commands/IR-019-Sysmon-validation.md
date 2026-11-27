# IR-019 — PowerShell validation reference

Run only in the authorized CLIENT01 lab, in elevated Windows PowerShell. These are selected commands from the exercise, not an unattended script. Existing XML files are prerequisites; do not overwrite the original backup. The exact XML is retained locally.

## Review and deployment

```powershell
[xml]$Original = Get-Content 'C:\IR019\Sysmon-Original-Backup.xml' -Raw
[xml]$Review = Get-Content 'C:\IR019\Sysmon-Enhanced.xml' -Raw
$Review.SelectNodes('//FileCreate') | ForEach-Object {
    [PSCustomObject]@{
        Action = $_.GetAttribute('onmatch')
        FilenameConditions = $_.SelectNodes('.//TargetFilename').Count
    }
}
$AddedRule = $Review.SelectSingleNode('//FileCreate[@onmatch="include"]/TargetFilename[text()="C:\IR019\"]')
if ($AddedRule) {
    [void]$AddedRule.ParentNode.RemoveChild($AddedRule)
    $Original.OuterXml -ceq $Review.OuterXml
}
# Only after reviewing the intended change:
& 'C:\Windows\Sysmon64.exe' -c 'C:\IR019\Sysmon-Enhanced.xml'
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 16
} -MaxEvents 1 | Format-List TimeCreated,Id,RecordId,Message

```

## Positive and negative tests

Run separately; verify the files and query output. The original test used a three-second wait, which does not guarantee delivery.

```powershell
$RetestStart = Get-Date
Set-Content 'C:\IR019\Detection-Retest.txt' 'IR019 Authorized Detection Validation'
Start-Sleep -Seconds 3
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 11
    StartTime = $RetestStart
} | Where-Object {$_.Message -like '*C:\IR019\Detection-Retest.txt*'} |
Format-List TimeCreated,Id,RecordId,Message

$ControlStart = Get-Date
Set-Content 'C:\IR019-Control.txt' 'Authorized negative control'
Start-Sleep -Seconds 3
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 11
    StartTime = $ControlStart
} -ErrorAction SilentlyContinue |
Where-Object {$_.Message -like '*C:\IR019-Control.txt*'} |
Format-List TimeCreated,Id,RecordId,Message
Get-Item 'C:\IR019\Detection-Retest.txt','C:\IR019-Control.txt'

```

## Process correlation (historical record)

```powershell
$FileEvent = Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -FilterXPath '*[System[EventRecordID=116769]]'
[xml]$EventXml = $FileEvent.ToXml()
$ProcessGuid = ($EventXml.Event.EventData.Data |
Where-Object {$_.Name -eq 'ProcessGuid'}).'#text'
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-Sysmon/Operational'
    Id = 1
} -MaxEvents 3000 |
Where-Object {$_.Message -like "*$ProcessGuid*"} |
Format-List TimeCreated,Id,RecordId,Message

```

Record IDs are host-specific. Inspect ProcessGuid versus ParentProcessGuid; the broad text match may return children. The negative query suppresses errors, so absence is bounded and should not be treated as proof of no activity.

## Evidence integrity

```powershell
$Paths = @(
    'C:\IR019\Sysmon-Original-Backup.xml'
    'C:\IR019\Sysmon-Enhanced.xml'
    'C:\IR019\Detection-Validation.csv'
)
$Manifest = foreach ($Path in $Paths) {
    Get-FileHash -LiteralPath $Path -Algorithm SHA256 |
    Select-Object Path,Algorithm,Hash
}
$Manifest | Export-Csv 'C:\IR019\Evidence-Hash-Manifest.csv' -NoTypeInformation
Import-Csv 'C:\IR019\Evidence-Hash-Manifest.csv' | ForEach-Object {
    [PSCustomObject]@{
        File = Split-Path $_.Path -Leaf
        IntegrityVerified = ((Get-FileHash -LiteralPath $_.Path -Algorithm SHA256).Hash -eq $_.Hash)
    }
}
Get-FileHash -LiteralPath 'C:\IR019\IR019-Evidence-Package.zip' -Algorithm SHA256

```

Do not regenerate the manifest when verifying historical evidence; compare against the previously retained manifest. The archive hash command assumes the archive already exists. See the [report](../reports/IR-019-Sysmon-Detection-Engineering.md) for observed outcomes.
