# Investigation queries

Validate table availability, field names, permissions, and time zone in the target environment. Run queries in the correct client workspace and add the deployment's approved customer discriminator when multiple clients share a workspace.

Replace example values before execution. Start with a narrow time range to control cost and noise.

## Inspect a table sample

```kusto
TableName
| take 10
```

## Broad search over the last seven days

Broad search can be expensive. Narrow the tables and time range whenever possible.

```kusto
search in (*) "term to find"
| where TimeGenerated >= ago(7d)
| take 100
```

## Defender antivirus-related device events

```kusto
let Lookback = 7d;
let TargetDevice = "device-name";
DeviceEvents
| where TimeGenerated >= ago(Lookback)
| where DeviceName =~ TargetDevice
| where ActionType contains "Antivirus"
| project TimeGenerated, DeviceName, ActionType, InitiatingProcessAccountName,
          InitiatingProcessFileName, AdditionalFields
| order by TimeGenerated desc
```

## Potential port scan activity on a device


```kusto
set query_now = datetime();
let PortScanThreshold = 50;
let PortCounts =
    _Im_NetworkSession
    | where ipv4_is_private(SrcIpAddr) == false
    | summarize AttemptedPortsCount = dcount(DstPortNumber)
        by SrcIpAddr, TimeGenerated = bin(TimeGenerated, 5m);
_Im_NetworkSession
| where ipv4_is_private(SrcIpAddr) == false
| extend TimeGenerated = bin(TimeGenerated, 5m)
| join kind=inner PortCounts on SrcIpAddr, TimeGenerated
| where AttemptedPortsCount > PortScanThreshold| where AttemptedPortsCount > PortScanThreshold
```

## Outstanding CVEs grouped by device out of a list
```kusto
let targetcves = dynamic([
"CVE-####-#####", "CVE-####-#####"
]);
DeviceTvmSoftwareVulnerabilities
| where CveId in (targetcves)
| summarize
    DeviceName = any(DeviceName),
    CVEs = make_set(CveId, 200),
    Vendors = make_set(SoftwareVendor, 200),
    Products = make_set(SoftwareName, 200),
    SeverityLevels = make_set(VulnerabilitySeverityLevel, 20)
    by DeviceId
| order by DeviceName asc
```
